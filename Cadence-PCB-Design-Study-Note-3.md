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
（1）手工摆放元件，Place，mannually，打开Placement List对话框下拉菜单选择Components by refdes，   
  
  
