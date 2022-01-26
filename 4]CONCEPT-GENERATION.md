# 4.1 ESTABLISHING FUNCTIONS:
## FUNCTION IN PERSPECTIVE OF USER AND DESIGNER

|SL NO.|USER PERSPECTIVE|DESIGNER PERSPECTIVE|
|------|----------------|--------------------|
|1|Make a rangoli Design|Place the holder for rangoli bottle|
|2| Indication when rangoli gets over in the container |Place a sensor for detection of rangoli when it gets over|
|3|Machine should play music while dispensing rangoli| Move the bot|
|4|Indication when the design is completed|Pour the rangoli in appropriate quantity|
|5|Refill the rangoli(both colour and white) bottle when it gets over|Detect the obstacle|
|6|	|Move the bot to the right| 
|7|	|Move the bot to the left|
|8|	|Move the bot backwards|
|9|	|Move the bot to the front|
|10|	|Check the availabilty of rangoli|
|11|	|Refill the colour|
|12|    |Store Rangoli|
|13|    |Alert by giving alarm if there is any obstacle|
|14|    |Casing the bot by some appropriate material|

## 4.2 FUNCTION TREE:
![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/resources/images/flowcharts/function-tree.jpg)

## 4.3 MORPHOLOGICAL CHART:

|Sub functions|Means 1|Means 2|Means 3|Means 4|Means 5|
|------------|-------|-------|-------|-------|-------|			
|Indication when rangoli gets over|LED|Music|Beep|LCD Screen|LED Pins|
 |Pics|![](https://m.media-amazon.com/images/I/51WCKPn1JyL.jpg)|![](https://yt3.ggpht.com/jDNqXA_oVtceDYJVGbIGQTORj0iy38ycJ88R619zwiH9RFKXxPsTqu9y54ZksPzungtRkl5a=s900-c-k-c0x00ffffff-no-rj)|![](https://play-lh.googleusercontent.com/9c_xBp2dlt_rjNx0F3wAe_uVGnpR4_W3lyfTCBvrdDENVCAgovZ7xh2s8rPdb_jIe8yU)|![](https://docs.arduino.cc/static/3125b3e443d4d75010f8547b6b5acca4/1ff84/A000096_featured_2.png)|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS2niQYQIs0NkwUMMXkPcvbH694jWd4sKAZkA&usqp=CAU)
|Draw rangoli |Stensils|Bottle with a hole|Cones|Marble rangoli fillers|Funnel|
|Pics|![](https://m.media-amazon.com/images/I/81R+eChJi2L._AC_SX466_.jpg)|![](https://manoa.hawaii.edu/sealearning/sites/default/files/styles/third-page-width/public/aquaponics%20hole%20in%20cap_0.jpg?itok=OJp4E5C_)|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQpIBEnBmdY5mT_NxWMr7LSQioW-icsBk_vgQ&usqp=CAU)|![](https://images-eu.ssl-images-amazon.com/images/I/41Ny8FplY1L._SR600%2C315_PIWhiteStrip%2CBottomLeft%2C0%2C35_SCLZZZZZZZ_FMpng_BG255%2C255%2C255.jpg)|![](https://rukminim1.flixcart.com/image/416/416/kazor680/funnel/g/g/y/funnel-2-fidi-original-imafsgyt7ptkhbbg.jpeg?q=70)|
|Detect obstacle|Ultrasonic Sensor|Infrared Sensor|LIDAR|Sharp Distance Sensor(10-80cm range)|
|Pics|![](https://www.bananarobotics.com/shop/image/cache/data/sku/BR/0/1/0/0/2/BR010020-HC-SR04-Ultrasonic-Distance-Sensor-Module/HC-SR04-Ultrasonic-Distance-Sensor-Module-600x600.png)|![](https://5.imimg.com/data5/QH/MZ/FF/SELLER-43948449/ir-infrared-obstacle-avoidance-sensor-module-for-arduino-500x500.jpg)|![](https://cdn.sparkfun.com/r/500-500/assets/parts/1/2/7/4/2/14588-TFMini_-_Micro_Infrared_Module-04.jpg)|![](https://robu.in/wp-content/uploads/2016/03/im130619002_3-768x768.jpg)
|Move the bot|Roller|Wheels|Chain|Legs|
|Pics|![](https://www.rulmeca.com/euronet/contenuti/image/thumb/GUIDE-ROLLERS-thumb01.jpg)|![](https://rukminim1.flixcart.com/image/416/416/kgl5ua80/electronic-hobby-kit/8/u/z/2-pices-bio-yellow-wheel-for-making-small-robot-elbotics-original-imafwrrcxup8zhbg.jpeg?q=70)|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ2GYNmvw4X3zlhw5NBRLe_f3MlcxG-Gq3A7lotuEWt5ONMV0UcpSE4MKTybKAEQz_qu0I&usqp=CAU)|![](https://robu.in/wp-content/uploads/2017/07/robu-3-1.jpg)|
|Place a container to store rangoli|Plastic Box|Oil Paper box|Rangoli pen|Plastic bottle|
|Pics|![](https://5.imimg.com/data5/SELLER/Default/2020/9/IS/YG/ZX/24944459/vibrant-6-colour-rangoli-powder-200-gm-each-with-transparent-storage-box-500x500.png)|![](https://www.sinceyoungpackage.com/wp-content/uploads/oil-proof-kraft-paper-tray-wholesale04.jpg)|![](https://5.imimg.com/data5/SELLER/Default/2021/1/AC/QJ/GZ/24420519/rangoli-pen-multi-5-500x500.jpeg)|![](https://m.media-amazon.com/images/I/7120lE1T5iL._SL1500_.jpg)
|Control System| Arduino remotes| Radio control remote|Wireless relay module|
|Pics|![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/38/Arduino_Uno_-_R3.jpg/220px-Arduino_Uno_-_R3.jpg)|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSxZrHvbDm7exzTjHwgDnxHbOgPhX-290zGKw&usqp=CAU)|![](https://robu.in/wp-content/uploads/2017/09/HTB1Nl5ARXXXXXc.XFXXq6xXFXXXt.jpg)
|Direction Change|DC motor|Servo motor|Stepper motor|Driver motor|
|Pics|![](https://res.cloudinary.com/rsc/image/upload/b_rgb:FFFFFF,c_pad,dpr_1.0,f_auto,q_auto,w_700/c_pad,w_700/F2389721-01.jpg)|![](https://m.media-amazon.com/images/I/61yfIwAxe0L._SL1421_.jpg)|![](https://a.pololu-files.com/picture/0J2976.1200.jpg?adc8ad7532399b7ff1e0f1ccf516a582)|![](https://m.media-amazon.com/images/I/51rn7-C8WmL._AC_SS450_.jpg)
|Casing materials|Plastic body|Steel body|Aluminium body|
|Pics|![](https://sc04.alicdn.com/kf/HTB1EzFkgMoQMeJjy0Foq6AShVXat.jpg)|![](https://i.pinimg.com/736x/4c/10/da/4c10da916211cb12e16d08f8e2cc668a.jpg)|![](https://content.instructables.com/ORIG/FAS/K1X3/J5IFXYUN/FASK1X3J5IFXYUN.jpg?auto=webp&frame=1&width=320&md=cea1817ae04447c24be9f1927bd5f154)|

## 4.4 GENERATED CONCEPTS:

DESIGN 1 

![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/resources/images/design/design-1.jpg)

DESIGN 2

![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/resources/images/design/design-2.jpg)

DESIGN 3

![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/resources/images/design/design-3.jpeg)

DESIGN 4

![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/resources/images/design/design-4.jpg)

						
						
						