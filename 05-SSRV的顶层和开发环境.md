SSRV基于Syntacore的SCR1项目。SCR1是顺序执行的RV32IMC的CPU内核。它有一个完善的开发环境，用户可以在linux上编译出供SCR1运行的二进制文件，然后借由verilog仿真器来运行，可以在仿真器直接看到执行效果。它是一个非常完备的项目，是软件和硬件结合起来运行良好的开发包。在RISCV的众多CPU内核工程中，是不多见的。

SSRV借助于SCR1的这一优势，把SSRV可综合的verilog代码嵌入到这一开发环境中。实现方式是：开发出一个和SCR1内核同样的接口顶层，然后通过“李代桃僵”的方式，用SSRV内核来取代SCR1内核运行。这样做，不仅能够借用SCR1的软件编译环境，而且能够在CPU内核开发时有一个运行正确的标杆作为参考，方便调试时作为比对模板。在运行同样的代码时，可以通过评估所需要的时间来比较SSRV和SCR1的性能。

在testbench/tb_ssrv.v这一文件内。通过把SCR1的内核信号引入，连接入SSRV的顶层。SCR1对资源的使用就完全由SSRV来取代进行了。在现阶段，只是使用了它的指令读取接口和存储器访问接口。它的例化接口如下：

    ssrv_top u_ssrv(
        .clk                    (clk                ),
        .rst                    (rst                ),
        // instruction memory interface	
        .imem_req               (imem_req           ),
        .imem_addr              (imem_addr          ),
        .imem_rdata             (imem_rdata         ),
        .imem_resp              (imem_resp          ),
        .imem_err               (1'b0               ),
        // Data memory interface
        .dmem_req               (dmem_req           ),
        .dmem_cmd               (dmem_cmd           ),
        .dmem_width             (dmem_width         ),
        .dmem_addr              (dmem_addr          ),
        .dmem_wdata             (dmem_wdata         ),
        .dmem_rdata             (dmem_rdata         ),
        .dmem_resp              (dmem_resp          ),
        .dmem_err               (1'b0               )		
    
    );

可以看到，现阶段SSRV的主要接口只有指令读取和存储器访问。系统接口包括：一个上升沿有效的时钟信号clk和一个高电平有效的复位信号rst。时钟和复位信号类型可以通过define.v的定义来轻松改变。

指令imem接口的信号非常简单：imem_req为高电平表示读取地址为imem_addr的指令。指令存储通过imem_resp高有效来表示指令已取，位于imem_rdata。如果读取过程中发生了错误，那么在imem_resp高有效时imem_err也置为高电平。在SCR1的设定中imem_rdata的位宽为32 bit，但SSRV具有高性能处理能力，它如果一次读取多条指令，会对性能有很大的提升。因此设定SSRV的imem_rdata可以配置为32、64、128…等bit位宽。verilog定义：WIDE_INSTR_BUS可以来进行切换。如果定义了WIDE_INSTR_BUS，那么可以直接从imem内读取超过32 bit的数据；否则，沿用SCR1的32bit位宽。

存储器接口的定义类似于AHB-lite接口。dmem_req是高电平有效的操作发起信号；dmem_cmd的高低用来区分读写操作；dmem_width是表示字或半字或字节操作；dmem_wdata是写数据。dmem的应答信号包括三个：dmem_resp为高电平表示应答有效，此时读数据位于dmem_rdata，本次读写状态位于dmem_err。

正如所有的电脑的输入输出都是键盘和屏幕一样，不管什么性能的CPU内核都会涉及到连接指令接口来处理存储器操作。SSRV希望通过配置不同的参数来达到不同的处理能力，希望以简单的接口来适配不同的CPU内核要求。

