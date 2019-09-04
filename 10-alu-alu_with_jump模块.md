输出执行的指令送入alu模块，它会根据para参数，从mprf模块内取出Rs0和Rs1，对mem指令进行地址或写数据准备，对alu指令计算出结果。

如果是alu指令，根据指令的格式准备操作数，然后得出结果，通过rd_sel/data这组信号送入mprf模块。

如果是mem指令，那么计算出mem参数、地址和写数据，送入membuf模块。

alu_with_jump模块在alu模块的基础上增加了跳转功能。如果是jalr、jal或jcond指令，通过本模块可以直接发出跳转申请，进行跳转。另外，还增加了额外的参数mem_extra_para，供membuf模块进行执行。
