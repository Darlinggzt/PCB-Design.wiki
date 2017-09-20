1 添加Footprint  
 （1） 在原理图中双击元件，添加Footprint（竖排显示属性，选中边框，piovt）;批量修改Footprint，选中类型相同的元件，选中Ctrl键拖动，右键Edit porperites；  
 （2） **生成网表**，首先检查连接，其次对整个工程索引编号（选中.dsn文件，Tools，Annotate，先Reset Part reference to ？，使原理图编号变为？，在重新编号，选择Unconditional reference update），然后进行DRC检查（不勾Check SDT选项），生成Netlist，选中.dsn，Tools,Creat Netlist