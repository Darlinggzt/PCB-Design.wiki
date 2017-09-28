**PCB Design**  
1 工具介绍  
（1） Allegro PCB Editor 用于创建修改设计文件，是主要的设计工具，有2种模式：layout mode和symbol creation mode；当我们进行**手工布局布线时，就工作在layout mode下**；symbol creation mode中可以创建修改Package symbol、mechanical symbol、format symbol、shape symbol、flash symbol。    
（2） **Padstack Designer** 创建及修改焊盘padstack，Allegro在创建零件封装时，焊盘需要单独设计，必须使用这个工具**先创建焊盘**。  
（3） DBDoctor 用于检查设计数据中的错误，在设计的每一个阶段执行，可以部分修复数据错误。在生成光绘文件前必须进行DBDoctor检查。  
（4） **Allegro Constraint Manager Allegro约束管理器**，布局布线约束规则的创建、管理、评估、检查等，如各种物理间距、线长、线宽等。  
（5） Allegro PCB Router 自动布线工具
（6） Allegro PCB SI 电路板信号完整性仿真工具，反射、串扰等噪声分析。  
（7） Allegro PCB PI 电源完整性仿真工具。  