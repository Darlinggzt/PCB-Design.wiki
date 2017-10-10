**创建电路板**  
1 创建工程  
（1） 打开PCB Editor，File，New，选择Board（手工创建），设置工程存放目录；    
（2） 设置绘图区域的尺寸，Setup，Design Parameter（User Units选择Mils，Size选择Other，Accuracy选择2,）；  
（3） 添加板框，Add，Line，在Options下 选择Board Geometry，再选择Outline（坐标画线）；倒角设置，在Manufacture下Drafting下选择Chamfer（45度角）和Fillet（圆弧角），这里选择Fillet，在右栏Options中填写圆弧半径Radius（80大约是2mm），点击所对应角的两边线框；  
（4） **添加允许布线的区域**，这里设置距离板边100mils，在Setup中选择Areas（Package keepin允许摆放区域，Package keepout不允许摆放区域，Route Keepin允许布线区域，Route Keepout不允许布线区域），选择Route Keepin，设置好后在Areas选择Package keepin（可输入坐标也可使用Z-Copy命令（在Edit中选择Z-Copy，在右栏Optios中选择Package Keepin，在offset中可写入40.00，意思是向内缩进40mils，在选中Route Keepin线框，点击））  
（5） 添加安装孔，Place，Mannually，在Advanced Setting下勾选Library，在Placement List里面可选择自己需要的安装孔，可先放置安装中在板子里面，再选择Edit，选择Move，使用坐标命令放置；  
（6） 设置板子层叠结构，Setup，Cross-Section；  
（7） **内垫层铺铜**，在Edit中选择Z-copy，在options中选择ETCH（走线），GND，勾选Creat dynamic shape，使offset为0，同样设置POWER层；  
**2 布局前的准备工作**   
（1）**导入网表**，File，Import，Logic， 在Import logic type栏选择Design entry CIS，在Import directory栏中找到我们生成网表所在的目录；  
（2） 栅格点设置，Setup，Grid，可将非电气栅格点和电气栅格点设置不同；  
**3 PCB布局**  
（1）手工摆放元件，Place，mannually，打开Placement List对话框下拉菜单选择Components by refdes;  
（2）元件放置底层，选中元件（先在Find里面需勾选Symbol），可在右栏对话框中Options栏勾选上Mirror或者选中元件放置PCB板放置区域，右键选择Mirror即可；对已放置好的元件如果需要镜像，则Edit，Mirror； 
（3）对已放置好的元件旋转，Edit，Move，选中元件，右键Rotate；  
（4）原理图感知器件摆放，在OrCAD Capture CIS中选中工程， Options，Preferences，Miscellaneous，在Intertool Communication栏中勾选上Enable Intertool Communication；  
（5）在OrCAD capture CIS中选中工程中要摆放的元件，右键选择PCB Editor Select，这样就可以在PCB Editor中摆放了  
（6）**将整个页面上的元件摆放到PCB中**，选中工程中的Schematic需要整体摆放的页面，Editor，Browse，Parts，点击OK，在列表中选中所有元件，点击Edit，Properties（编辑属性），点击New，在填写栏中写入需要的属性和值（如Page，1），设置好后点击OK，关掉窗口并保存；重新选中工程文件，Tools，重新生成Netlist，点击Setup，Edit，修改记事本中代码在ComponentInstanceProps栏中加入PAGE=YES（激活PAGE），保存，勾选上Create or Update PCB Editor Board，在Options栏中填写自己所画PCB的路径，**勾选上Allow User Defined Properties**，在PCB Editor中重新导入网表，File，Import，Logic，勾选Creat user-defined properties；利用快速摆放，Place，Quickplace，选中Place by property/value填写刚刚设置的Page和相应的值，然后再Edge中可选择摆放区域，在Board Side可选摆放在顶层还是底层，设置好后点击Place  
（7）**Allegro中删除元件，先点一下删除delete，再讲需要删除的元件或者管脚括起来，然后再点一下删除delete或者ESC键**  
（8）**整体导入所有元件**，导入网表后选择Place，Quickplace，勾选上place all components，在placement Position勾选上Around package keepin；电路板布局，选择Edit，Move，在Find标签里面选择Symbol，输入要找的元件名字，那么元件就会跟随你的鼠标；  
**4 PCB板布线准备**  
（1） **约束的设置**，点击菜单中标有“CM”（Cmgr）字样按钮，约束区域规则示例（点击Physcial，选中All Layers，点击工程名，右键Creat，Region，创建一个名字并保存，此时工程名处出现一个“+”号，点击加号，在下拉栏中设置线宽等参数，设置好后关闭窗口；下面画约束区域，点Shape，Rectangular，在右侧Options栏中Active Class and Subclass栏中选择Constaint Region并选择All，在Assign to Region中选择刚刚创建的约束规则，点击OK；再在PCB区域画出约束框，右键Done）或者**点击Physcial，选中All Layers，修改里面参数**     
（2）过孔添加，Setup，Constranint，Physical constraint set下的All Layers，点击右侧PCS对应的via栏（单击即可），弹出Edit Via List对话框，在左边选择所需的via类型，它会自动出现在右侧，将要默认的via类型up到第一就行；   
（3）**设置网络走线**，先找到网络的连线标号，Display，Element，在Find栏中只勾选上Nets，找到Nets标号名；再在Setup，constraint，physical，点击Net，修改需要特别处理的走线线宽；   
（4）**约束区域作用**：可改变走线宽度，方便走线（外部走线是30mil，在芯片内部只能走8mil），操作方法见（1）；  
（5）走线栅格点设置（通常比布局栅格点小），Setup，Grid，设置里面走线格点参数如栅格点设置成1mil；  
（6）显示飞线设置，Display，Show Rats，这里可以显示器件、走线等，如选择Nets，则需点击Net就行；Display，Blank Rats则是关闭飞线  
（7）不同颜色高亮不同网络（电源分割），Display，Highlight，右栏Find中单独勾选上Nets，Options中选择你需要高亮网络的颜色，如选择地网络为蓝色，再点击地网络。  
**5 PCB布线**  
（1） BGA封装先对内部电源地进行扇出操作，Route，Fanout By Pick，在Find栏只勾选上Comps，点击BGA零件，此时可能只引出了信号线，电源和地没能引出，则在进行fanout之前先在Constranint中暂时清除电源和地的约束，再进行Fanout  
（2）手工走线，Route，Connect（F3）；  
（3）多引脚走线，Route，Connect，按住左键框住需要并行走线的引脚，再走线；  
（4）蛇形走线（满足时序要求），Route，Delay Tune，Options栏中选择走线层次，Style中选择走线方式，设置完后，点击需要设置蛇形线的Net，拉出一个方框；   
（5）测量，Display，Measure  
（6）铺铜操作（一般是针对电源和地），内垫层铺铜采用Z-Copy（初学者内垫层采用正片）；某一区域铺铜设置，Shape，选择铺铜形状（Polygon多边形、Rectangular、Circular），如选择Rectangular，在右栏Options选择Etch，Top，Shape Fill栏中选择哪种形式铺铜，在Assign net name选择指定网络，在需要铺铜区域进行铺铜；编辑铺铜边界，Shape，Edit Boundary，点击铺铜边界，在Segment Type选择走线方式，再点击边界，如走线矩形，最后一定要回到边界  
（7）手工挖空，Shape，Mannual Void，选择挖空形状，点击铜皮挖空  
（8）删除孤岛，Shape，Delate Islands，在options栏中选择层次，点击Delete all on layer  
（9）铜皮合并，Shape，Merge shapes，逐个点击同一网络，同一性质（静态铜皮、动态铜皮）的铜皮  
**6 最后检查**    
（1）未布线检查，Tools，Quick Reports，Unconnected Pins Report；  
（2）动态铜皮检查，Tools，Quick Reports，Shape Dynamic State；  
（3）孤岛检查，Tools，Quick Reports，Shape Islands；  
（4）DRC检查，Tools，Quick Reports，Design Rules Check Report；  
（5）数据库检查，Tools，Update DRC，勾选上Update all DRC和Check shape outlines，点击Check  
**7 生成丝印**  
（1）加入测试标记，Add，Text，在Options栏选择Manufaturing，Autosilk_Top，可设置Marker size大小  
8 光绘文件  
（1）Manufaturing，Artwork，
  



  
  
