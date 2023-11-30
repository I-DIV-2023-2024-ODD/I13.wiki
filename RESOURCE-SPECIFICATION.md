## TORQUE CALCULATION 

to find T = F*r 
to find F
F=density * mass 
m= m1 + m2 + m3 +m4 
m1 = 0.018
m2 = 0.6 
m3 =?
m4 = 0.3

 to calculate m3 
m3 = e*v 
where e= 7.8 g/cm^2

v= v1 +v2+ v3
v1 = volume of cylinder 
v2 = volume of front plate 
v3 = volume of hollow cylinder 

 v1 = pi * radius^2 *  height 
where r = 3  h= 1 
    = 3.142*(3)^2*1 
    = 3.142*9*1
    =28.26 

v2 = volume of front plate 
v2 = l*b*h
   = 7 * 4* 0.2 
   = 5.6 

v3 = volume of hollow semi cylinder 
     pi * ( R^2 - r^2)h/2
     3.142 * (3) *7 /2 
     51 /2 
     25.5 

v= v1 + v2 + v3 
 = 28.26 + 5.6 + 25.5 
v= 59.36 

m3 = 0.465 

F = density * mass 
  = o.7 ( o.018 + 0.6 + o.465 .0.3 )/2 
F = 0.484 

T= F*r 
 = o.483 * 4 
  = 1.93 
T = 1.93 * 1.5 
 therefore RPM of motor shall be 100 



## POWER ADAPTER CALCULATION 

DC geared motor current = 500mA 
we require  1 DC motor 
    1* 500 mA = 500 mA 

there are many others sensor ,LED and arudino board  which consume some amount of current so consider factor of safety (FOS)
FOS is 1.2

hence after considering FOS 
500 * 1.2 = 600mA 

the adapter  which we select  should be more than above calculated value 


     
## CARBON FOOT PRINT
Assuming that machine works for 5 hours a day

carbon footprint is amount of carbon-di-oxide released into atmosphere as a result of activity

1.Total usage in a day = 12w*5h =60wh=0.06 kwh

2. yearly usage =0.06*300 days=18kwh

3.assuming cost of energy is Rs8/kwh

yearly money spent = 18kwh*Rs8 =Rs144

4.Assuming carbon emission factor is 0.85kg of co2/year

  = 18 kwh*0.85 kg of co2/ year =15.3 kg of co2

therefore carbon emission by vegetable cutting machine is 15.3 kg of co2 per year 







