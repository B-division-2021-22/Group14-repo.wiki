# Motor Sizing and Power calculation:
## Motor sizing:
1.Mass of Pinion=0.200 kg

2.Mass of rack=20* 3* 2=120 *1.185 *10^-3==0.1422 kg

3.Dead mass=0.3318 kg

4.Motor mass=2* 0.3=0.60 kg

5.Total mass=(0.1422+0.3318+0.600+0.20)* 1.5=1.911 kg

6.Load on each motor= 1.911/2=0.9555 kg

7.Force(F)= 0.4* 0.9555* 9.8= 3.7455 N

8.Radius of pinion (r)=5/100=0.05 m

9.Torque(T)=3.7455* 0.05= 0.187275 Nm
           =0.187275* 10.197= 1.90967=2 kg-cm

10.Motor required= 60 rpm

## Power Calculation:
DC= 60rpm

power required to motor

        300mA* 2 @ 12v =600 @ 12v

                       =600* 1.5 @ 12v

                       =900mA @ 12v

                       =0.9A @ 12v

#### Adapter required =1A @ 12V

power required for arduino uno

    (200mA+300mA) @ 5v =500mA @ 5v
                
                       =500 *1.5 @ 5v

                       =750mA @ 5v

#### Adapter required = 1A @5v

