**Content:**  
1.Use the **OrCAD Capture CIS** to design schematic.   
2.Use the **Cadence PCB Editor** to design PCB.   
3.光绘(Artwork)文件制作，生成Gerber文件.   
**Schematic：**  
1 Creat a new schematic   
  (1) 首先先创建一个工程，选中SCHEMATIC1，Design，New Schematic Page,或者是选中SCHEMATIC1，右键New Page;  
  (2) 删除Schematic，选中当前要删除的Page，Design，Delete或者是选中当前要删除的Page，直接在电脑上按Delete键;  
  (3) 重命名，选中Page，Design，Rename或者选中Page，右键Rename;  
  (4) 放大缩小，以鼠标为中心，I放大，O缩小或者用鼠标滚轮放大缩小;  
  (5) 设置文件尺寸等，Options，Design Template;背景颜色Options，Preferences；  
  (6) 开始，Cadence，Design Entry CIS进行Schematic设计;    
2 Creat a Library  
  (1) 创建Lib，File，New，Library;  
  (2) 将Lib移动到自己的盘目录中，选中Lib，右键Save AS放置到自己所设位置;  
  (3) 新建元件，选中Lib(D：StudySoft。。。)，右键New Part;  
  (4) 拖动鼠标，选中要修改的引脚，以一个文档形式修改，右键Edit Properties;  
  (5) 显示元件属性Options，Part Properties可修改元件属性如隐藏管脚名字;  
  (6) 设置栅格，任意起点和终点，Options，Preferences，Grid Display，取消Pointer snap to grid的勾，完成;完成绘图后，还需勾上  
  (7) 元件分块，New Parts，Parts per Pkg（元件分为几部分来画），Package Type（Homogeneous 同质，芯片内部结构相同如NE5532；Heterogeneous 芯片上每个模块功能不同），Homogeneous画好一个后Ctrl+N，自动切换到另一个，但需修改引脚编号，Ctrl+B返回上一级;Heterogeneous功能不同，不需额外画电源管脚      
  (8) 放置正负极性，Place Text，再设置栅格点，双击可修改;  
3 Schematic  
  (1) 元件编号，选中原理图文件，Tools，Annotate，Action内选择Incremental reference update;  
  (2) 原理图中使用Heter属性元件时，需现在库中修改Options，Part Properties，New Property（填写Name和Value）;  
  (3) 点击原理图编辑框，选择菜单栏中Place或者快捷键P，软件本身库选择（安装目录下，tools，capture，library，）电容电阻库（Discrete.olb）；库搜索，点击search for part（这里是搜索安装目录下库），填写需要搜索的元件符号，搜索。  
  (4) 连线place wire，鼠标右键End wire；快捷键W，结束不与其他元件连线，w后连线双击，连线任意角度连接，选择wire，按住shift  
  (5) 使用网络名称（Net），点击Place net alias（注意这里的net是在**同一个Schematic**下连接）；悬空引脚，使用标号place no connect  
  (6) 放置总线，Place Bus，总线编号名字不能有数字，总线和信号线之间只能用网络名称相连（总线与信号线连接Place bus entry）；  
  (7) **不同原理图**上的链接，Place off-Page Connector  
4 编辑原理图  
  (1) 选中工程，Edit，Browse，Parts（可查看元件编号和值），  
  (2) 电气规则检查，选中工程，Tools，Design Rules Check，  
  (3) 查找Edit，Find  
  (4) 元件的更新和替换，打开Cache，选中要替换的元件，Replace Cache；选中要更新的元件，Update Cache；Cleanup Cache清除不存在的元件；    
  (5) 移动元件，打断连接，Alt+选中元件  
5 添加Footprint  
 （1） 在原理图中双击元件，添加Footprint（竖排显示属性，选中边框，piovt）;批量修改Footprint，选中类型相同的元件，选中Ctrl键拖动，右键Edit porperites；  
 （2） **生成网表**，首先检查连接，其次对整个工程索引编号（选中.dsn文件，Tools，Annotate，先Reset Part reference to ？，使原理图编号变为？，在重新编号，选择Unconditional reference update），然后进行DRC检查（不勾Check SDT选项），生成Netlist，选中.dsn，Tools,Creat Netlist  
6 元件清单和打印原理图  
 （1）生成元件清单：选中.dsn工程，Reports，CIS Bill of Materials，Standard，可选择默认也可选择输出为excel；  
 （2）打印出图：选中.dsn，选择File，打印；可设置打印区域文字，选择原理图，右键Schematic Page Properties，Grid Reference，保存，再选中.dsn，选择File，打印；  