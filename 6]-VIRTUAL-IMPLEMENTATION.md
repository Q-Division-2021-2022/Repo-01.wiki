## 3D MODELING:
### WHEELS:-
![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/3D-modeling/Wheels.png)

### DC MOTOR:-
![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/3D-modeling/dc-motor.png)

### MOTOR CLAMP:-
![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/3D-modeling/motor-clamp.png)

### RANGOLI PEN:-
![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/3D-modeling/rangoli-pen.png)

### SCREWS:-
![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/3D-modeling/screw.png)

### BOLT:-
![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/3D-modeling/bolt.png)

### BASE:-
![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/3D-modeling/base.png)

### IR SENSOR:-
![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/3D-modeling/ir-sensor.png)

### SERVO MOTOR:-
![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/3D-modeling/servo.png)

### ARDUINO:-
![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/3D-modeling/arduino.png)

### CASING:-
![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/3D-modeling/casing.png)

### FINAL-ASSEMBLY:-
![](https://github.com/Q-Division-2021-2022/Repo-01/blob/master/3D-modeling/final-assembling.png)

## CIRCUIT DIAGRAM:
![](https://raw.githubusercontent.com/Q-Division-2021-2022/Repo-01/master/circuit-diagram/finalcircuit.png)

## FLOWCHART:
![](https://raw.githubusercontent.com/Q-Division-2021-2022/Repo-01/master/flowchart/flowchart.png)

# BILL OF MATERIALS:
|SL NO|PART NAME|MATERIAL WITH WHICH PART IS MADE OF|DESCRIPTION ON ABOUT|QUANTITY REQUIRED|
|-----|---------|-----------------------------------|--------------------|-----------------|
|1|Servo motor|-|90 degree|1|
|2|DC motor|-|60 rpm|2|
|3|Casing up down|Foam sheet|Length-555mm,Breadth-365mm|1|
||Casing Right left|Foam sheet|Length-50mm,Breadth-365mm| |
||Casing front back|Foam sheet|Length-555m,Breadth-50mm| |
|4|Rangoli pen|plastic| |1|
|5|Wheels||12mm diameter|4|
|6|Screws||12mm with 24 bolts|12|
|7|Screw slots|||4|
|8|Small screw||12mm diameter with 10 bolts|8|
|9|Battery||9V|2|
|10|Arduino Mega|||1|


### MOTOR SIZING BATTERY SIZING:


Total mass calculation


MOTOR SIZING

Density of pvc= 1.38g/cubic cm

Density of rubber= 1.52g/cubic cm

 Volume of container= 3500cubic cm

Mass=volume of container*density of pvc=3500*1.38=4.8kg total volume of wheel

Total mass=4*(pvc volume density of pvc+rubber volume*density of rubber)
 4*(20*1.522+6.5*1.38)=1.314kg

Mass of dc motor=4*0.09=0.36kg
Mass of batteries=(for 12v)+(for 5v)=0.5+0.045=0.545kg

Total mass of the bot=4.8+1.314+0.36=7.019kg

### FORCE CALCULATION:

F=m*g F=7.019*9.8=68.78N

### TORQUE CALCULATION:

T=(F*D)/2

Diameter of wheel=10.5cm

T=(68.7862*10.5)/2=361.127N-cm

1 N-cm=0.098kg-Cm

T=362.124/9.8=36.8Kg-cm

Total torque=T*FOS=36.8*1.5=55.2Kg-cm

We are using 4 motor torque by 4=13.8kg-cm(approx)=14kg-cm=3.5rpm

### BATTERY SIZING:
| |sl no|components|operating voltage|maximum current|
|-|-----|----------|-----------------|---------------|
| |1|2 DC motor|12 v|1300mA|
| |2|1 arduino mega|12v|100mA|
| |3|1 IR sensor|5v|40mA|


