SSRV中的关键部件是可配置缓存器。通过使用它，可以达到灵活处理指令的目的。为了加深对它的理解，本节主要对它进行代码讲解。

![多输入多输出缓冲器模型](https://github.com/risclite/SuperScalar-RISCV-CPU/blob/master/wiki/png/ProjBuffer.PNG)

一般的缓存器模式是送来IN_LEN个数据，送出OUT_LEN个数据，它能保存的最大数据量为BUF_LEN。

最简单的缓存器一般是先入先出(FIFO)。也就是IN_LEN个输入数据，排列到缓冲器已存数据的后面，然后按照送入的顺序，优先选择先到达的已存数据，最为OUT_LEN个输出。我们假设每个数据的宽度为XLEN，缓存器已存数据的长度为buf_length。那么用verilog 表达如下：

    assign temp_data = buf_data|(in_data>>(buf_length*XLEN);

    assign out_data = temp_data;

在移出了out_length个数据后，最后缓存器还剩下的数据长度为：buf_length + in_length – out_length；缓存器还剩下的数据为： temp_data>>(out_length*XLEN)。

我们采用整体描述的方法来对这种FIFO模式的缓存器进行描述。但还有一种模式的缓存器，比如它的输出数据并不是连续的，而是离散的。比如缓存器的数据序号为0、1、2、3，可能是0和2作为输出，1和3继续留在缓存器内。这种离散型的输出，就涉及到对temp_data里面的每一个元素进行考察。根据每一个元素的特性来决定它的去留。在这里，用verilog来描述一个例子，以便于理解这种多输入多输出缓存器的特点。

假如输入的最大长度为常量IN_LEN，实际长度为变量in_length，数据为: in_data。已经保存在缓存器的最大长度为产量BUF_LEN，实际长度为变量buf_length，数据为buf_data。那么用temp_length和temp_data来表示两者的合并：

    assign temp_length = buf_length + in_length;
    
    assign temp_data = buf_data|(in_data<<(buf_length*XLEN));
    
    assign out_num[0] = 0;
    assign buf_num[0] = 0;
    assign chain_out_data[0] = 0;
    assign chain_buf_data[0] = 0;
    
    generate 
        genvar i;
        for (i=0;i<BUF_LEN;i=i+1) begin:gen_buf
            wire vld = (i<temp_length);
            
            wire [XLEN-1:0] data = temp_data>>(i*XLEN);
            
            assign out_num[i+1] = (cond & (out_num[i]<OUT_LEN)) ? ( out_num[i]+1) : out_num[i];
            
            assign go_out[i] = (cond & (out_num[i]<OUT_LEN) ) ? out_num[i] : OUT_LEN;
            
            assign buf_num[i+1] = (cond & (out_num[i]<OUT_LEN)) ? buf_num[i] : (buf_num[i]+1);
            
            assign go_buf[i] = (cond & (out_num[i]<OUT_LEN)) ? BUF_LEN : buf_num[i];
            
            assign chain_out_data[i+1] = chain_out_data[i]|(data<<(go_out[i]*XLEN));
            
            assign chain_buf_data[i+1] = chain_buf_data[i]|(data<<(go_buf[i]*XLEN));
        
        end
    endgenerate
    
    assign out_data = chain_out_data[BUF_LEN];
    
    assign out_length = out_num[BUF_LEN];
    
    assign to_buf_data = chain_buf_data[BUF_LEN];
    
    assign to_buf_length = buf_num[BUF_LEN];

通过对in_data和buf_data的合并，可以得到当前的数据的合集。然后使用generate语句对每一个元素进行检查。在这里使用变量cond表示当前检查的结果。如果它为真，表示可以作为输出的一个元素。当然，如果输出已满，那么它也只能留在缓存内。因此，使用cond & (out_num[i]<OUT_LEN)作为进入输出数组的判定条件。

out_num和buf_num这两个不断增加的变量，就好比进入输出序列或缓存序列的“售票员”。每接收一个新元素，也就是“售出一张票”，“售票员”会对售票序列号加一，一直到全部售完，售票序列号等于最大值。每一个获得票号的元素，那么根据票号，会在结果的序列里获得一个对应的位置。
最后，所有的元素评估完毕，那么就得到了两个数组：out_data和to_buf_data。这就是一次成功的筛选，根据某种规则，让同一个数组，分裂成了两个不等长度的数组。

这种筛选法用在SSRV上有两个用途，其中一个是schedule模块的乱序发射。在乱序发射时，需要对schedule模块的所有待选指令进行一次评估。某条指令在评估中，发现适宜执行，那么就送入上面的输出数组；如果不适宜执行或者输出已满，那么继续留在缓存内。另外一个用途是用在多个ALU的输出上。由于ALU既要输出到mprf模块，也要输出到membuf模块。那么这两个模块，都需要从ALU的输出中，筛选出符合自己需求的指令，排除掉不合的指令。那么这也是按照某条规则，对同一数组进行分类，分裂成两个不同的数组。

以上是讨论可配置、多输入多输出的缓存器的组成管理，下面讨论两个这样的缓存器如何进行输入输出交流。一个缓存器要输出数组给下一级的缓存器的输入，这要看下一级缓存器是打算如何处理这输入数据。按照处理方法，缓存器之间的接口分为三类。

第一类，完全是下一级缓存器占主动，下一级缓存器自认为能够保存输入的数据，那么发送一个信号，上一级按照实际情况送入数据。这种完全由下一级掌握主动性的模式，称为孤儿模式。信号传递方式是：下一级送一个缓存空信号，上一级送来尽可能多的数据，直到下一级觉得不能再接收信号，数据交流才结束。

第二类，是由上一级占据主动。上一级为下一级准备尽可能多的数据，下一级在接收后反馈实际收到多少数据；那么在下一时刻，上一级在排除掉已经接收的数据后，仍是发出尽可能多的数据，然后下一级再反馈实际收到多少。如此循环往复，上一级不知下一级需要多少，每次都是最多，这种模式可以成为母亲模式。信号传递方式是：上一级输出多少数据，下一级反馈实际收到多少，然后上一级扔掉实际接收的数据，为下一次输出新数据做准备。

第三类，仍是由上一级占主动。上一级完全了解下一级需要多少数据，它准备了恰好的数据送出。下一级在接收了数据后，无需做出反馈，也不会发生溢出现象。这种情况是发生在上一级对下一级了如指掌。上一级知道下一级的缓存器的大小是多少，已经存了多少，那么最多只给下一级发送剩下的那么多，保证下一级存满但不溢出。这种模式可以称为父亲模式。信号传递的方式是：上一级送给下一级数据数组，没有反馈信号。

这种多输入多输出的缓存器是实现SSRV灵活配置、高性能处理能力的保证。实际上，指令在处理的时候，情况是非常复杂，可能顺畅可能阻塞，使用多输入多输出缓存器可以在顺畅的时候保证数据的正常供给，在阻塞的时候，能够容纳一定的裕量，保证下一周期能够获得充足的供给。虽然缓存器越大越好，但受实现逻辑面积的困扰，通过配置缓存器的大小，可以实现对逻辑时序和面积的调整。

