**PCB Design**  
1 工具介绍  
（1） Allegro PCB Editor 用于创建修改设计文件，是主要的设计工具，有2种模式：layout mode和symbol creation mode；当我们进行**手工布局布线时，就工作在layout mode下**；symbol creation mode中可以创建修改Package symbol、mechanical symbol、format symbol、shape symbol、flash symbol。    
（2） **Padstack Designer** 创建及修改焊盘padstack，Allegro在创建零件封装时，焊盘需要单独设计，必须使用这个工具**先创建焊盘**。  
（3） DBDoctor 用于检查设计数据中的错误，在设计的每一个阶段执行，可以部分修复数据错误。在生成光绘文件前必须进行DBDoctor检查。  
（4） **Allegro Constraint Manager Allegro约束管理器**，布局布线约束规则的创建、管理、评估、检查等，如各种物理间距、线长、线宽等。  
（5） Allegro PCB Router 自动布线工具  
（6） Allegro PCB SI 电路板信号完整性仿真工具，反射、串扰等噪声分析。  
（7） Allegro PCB PI 电源完整性仿真工具。  
2 PCB Editor  
（1） 打开PCB Editor，选择Allegro PCB Design XL（打开后可在File里面选择Change Editor切换）  
（2） 类和子类，选择Display，Color/Visibility  
**3 制作元件封装**  
（1） 先建立焊盘，焊盘类型：Through（通孔类焊盘）、Blind/Buried（盲孔或者埋孔类焊盘）、Single（表贴类焊盘）；Layers：Begin Layer是焊盘实体所在的位置、SOLDERMASK_TOP（阻焊层，涂绿油用）、PASTEMASK_TOP（加焊层），可在Regular Pad、Thermal Relief（散热焊盘）、Anti Pad（边距焊盘）添加参数，**表贴类不需添加Thermal Relief（散热焊盘）、Anti Pad（边距焊盘）**，一般**PASTEMASK_TOP（加焊层）和Begin Layer是一样，SOLDERMASK_TOP（阻焊层）比Begin Layer大0.1mm**。  
（2） 创建元件封装，先打开PCB Editor，File，New，选择Package symbol，保存好元件位置；设置图纸尺寸：选择Steup，Design parameter Editor（Display页中控制部分元素的显示形式；Design页用于设置单位、图纸尺寸等参数；Text页用于设置文本大小；shape页设置覆铜参数；Route页设置布线相关参数；Mfg Applications页设置测试点、Thieving、丝印、尺寸标注等相关参数），选择Design，设置尺寸。  
（3） 放置元件2引脚，选择Layout，Pins，控制面板右侧，Connect（有电气连接的管脚）、Mechanical（无电气连接的管脚），选择Connect，找到我们需要的焊盘Padstack,Copy mode（Rectangular焊盘直线排列，Polar焊盘弧形排列），选择Rectangular；  
（4） 加入边框，Add，选择Line，使用坐标画线（i为增量，如ix 1.5）；画丝印层，选择Add，Line，选择Package Geometry类，选择Sillkscreen_TOP；画Place_Bound（作用在该区域禁止放入其他元件），选择Add，Rectangle，选择Package Geometry类，选择Place_Bound_TOP。  
（5） 参考编号，选择Layout，Labels，RefDes，在Assembiy_TOP和丝印层Silkscreen_TOP需加上  
（6） 存盘  
**4 自定义封装（先在PCB Editor创建形状，再在Pad Designer调用形状）**    
（1） 打开PCB Editor，New，在Drawing Type栏选择Shape symbol  
（2） 先创建BEGIN Layer：Shape（创建铜皮），Rectangular，创建矩形；Shape，Circular（创建弧形），将铜皮融合，选择Shape，Merge Shapes，点击铜皮；在File里点击Creat symbol；再创建SOLDERMask，和同上创建（只是大出0.2mm）  
（3） 做完（2）后，先需在PCB Allergro设置：选择Setup，User Preferences，点击Paths，修改padpath和psmpath路径（添加我们自定义器件的路径）；打开Pad Designer， 选中Begin Layer，  在Regular Pad栏的Geometry中选择Shape，点击Shape，找到我们刚刚创建的焊盘  
5 PQFP封装  
（1） 先在Options里面选择旋转角度，在手工右键旋转，左键确定  
6 通孔类封装  
（1） 打开PCB Editor（先做**flash焊盘**），File，New，选中Flash symbol设置好后，在菜单栏选中Add，Flash（Inner diameter内圆直径，Outer diameter外圆直径，Spoke width开口），然后File，Creat symbol    
（2） 打开Pad Designer，在Drill/Slot hole栏Hole type选择圆形钻孔Circle Drill，Plating（表示孔壁是否上锡）选择plated，钻孔直径Drill diameter中写1mm；在出光绘文件栏Drill/Slot symbol的Figure选择六角形HexagonX，characters可写A，Width和Height 1mm；   
（3） Layer层：选中Begin Layer，在Regular Pad栏Geometry中选择Square，Thermal Relief栏选择Square，Anti Pad栏选择Square（比表层数据大0.1mm），将Begin Layer的数据拷贝到End Layer层；**DEFAULT INTERNAL**（内层，重要，主要是和电源、地相接，需设计为负片格式），在Regular Pad栏Geometry中选择Circle，**Thermal Relief栏选择我们刚刚设计的焊盘**，Anti Pad栏选择Circle（比焊盘数据大0.1mm）  
（4） 建议普通圆形焊盘，将所对应的层的Geometry栏选择Circle，  
（5） 使用封装向导完成创建，打开PCB Editor，File，New，选择Package symbol（wizard），可选择不同的Package Type，选好后Next，点击Load Template，Next，选择尺寸单位和精度，在Refereence designator prefix中写入器件标号，如S*，Next，填写参数，Next，选择管脚焊盘（我们自己设计的）  
7 非电气属性封装（以电源插座为例）  
（1） 打开PCB Editor，建立Flash焊盘， Add选择Frectangle，画出需要扣掉的部分  
（2） 打开Pad Designer，在Drill/Slot hole栏Hole type选择Rectangle Slot，Plating（表示孔壁是否上锡）选择plated，Slot sizeX写入2.5，Slot sizeY写入1（矩形）  
（3） 设置Layer层  
（4） 无电气属性的空，在Parameter里面在Drill/Slot hole栏Hole type选择Circle Drill，Plating（表示孔壁是否上锡）选择Non_plated（不灌锡），Drill diameter写入1.7
  




