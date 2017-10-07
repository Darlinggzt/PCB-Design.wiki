**创建电路板**  
1 创建工程  
（1） 打开PCB Editor，File，New，选择Board（手工创建），设置工程存放目录；    
（2） 设置绘图区域的尺寸，Setup，Design Parameter（User Units选择Mils，Size选择Other，Accuracy选择2,）；  
（3） 添加板框，Add，Line，在Options下 选择Board Geometry，再选择Outline（坐标画线）；倒角设置，在Manufacture下Drafting下选择Chamfer（45度角）和Fillet（圆弧角），这里选择Fillet，在右栏Options中填写圆弧半径Radius（80大约是2mm），点击所对应角的两边线框；  
（4） 添加允许布线的区域，这里设置距离板边100mils，在Setup中选择Areas（Package keepin允许摆放区域，Package keepout不允许摆放区域，Route Keepin允许布线区域，Route Keepout不允许布线区域），选择Route Keepin