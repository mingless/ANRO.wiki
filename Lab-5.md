## anrobot_description

Zmodyfikowano ponownie pakiet z poprzedniego laboratorium. Dodano kilka plików źródłowych, które razem zajmują się wyznaczaniem trajektorii liniowej lub trapezowej dla punktu w przestrzeni lub dla stanów złącz.

#### Uruchomienie

>roslaunch anrobot_description invpointtrajectorydisplay.launch

Aby zmienić z interpolacji liniowej na nieliniową należy zmienić parametr `use_lin:=false`, albo
w trakcie działania programu zmienić parametr /use_lin komendą 
>rosparam set /use_lin ${value} 


#### Pliki źródłowe
##### src/inv_kinematics.cpp

Węzeł ten hostuje dwa serwisy: 

* /inv_kinematics - zajmuje się przetworzeniem zadanego punktu końcowego na stany jointów.
* /set_end_target - przyjmuje zadane parametry dla interpolacji ruchu punktu (lub odwrotnej kinematyki dla lab5) i przesyła je do dalszych węzłów na temacie "/target_end"

##### include/anrobot_description/trajectory.h i src/trajectory.cpp

Zawiera odpowiednio deklarację i implementację dwóch klas:

* Trajectory - zajmuje się obliczaniem kolejnych kroków w interpolacji trajektorii złącz. Nasłuchuje na topicu /joint_states
* InvTrajectory - to samo, ale dla konkretnego punktu w przestrzeni - w tym dla końcowego efektora. 

Obie z tych klas licza kolejne pozycje z częstotliwością 20Hz.

Inicjalizacja klasy InvTrajectory następuje poprzez wywołanie usługi:
>rosservice call /set_end_target "point:
>  x: 1.0
>  y: 2.0
>  z: -1.0" 

jeżeli podane zostanie niepoprawne położenie usługa zwróci informację o niepowodzeniu i będzie dalej oczekiwać na poprawne dane.

##### src/inv_gen_trajectory.cpp

Tworzy obiekt InvTrajectory.


#### Komunikacja

![](http://i.imgur.com/xjBva6v.png)

Graf ten nie pokazuje usług.