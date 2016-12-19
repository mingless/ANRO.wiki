## anrobot_description

Zmodyfikowano ponownie pakiet z poprzedniego laboratorium. Dodano kilka plików źródłowych, które razem zajmują się wyznaczaniem trajektorii liniowej lub trapezowej dla punktu w przestrzeni lub dla stanów złącz.

#### Uruchomienie

>roslaunch anrobot_description trajectorydisplay.launch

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

Obie z tych klas licza kolejne pozycje z częstotliwością 20Hz. Inicjalizacja parametrów dla klasy Trajektory następuje w pliku launch (jako parametry dla 

##### src/inv_gen_trajectory.cpp

Tworzy obiekt

##### src/set_param.cpp

Węzeł nasłuchujący na /joint_states, wywołujący wyżej wymienione usługi, po czym publikuje marker pokazujący pozycję końcową.

##### launch/fwd_kinematicsdisplay.launch

Uruchamia robotic_state_publisher, pobierając parametry z pliku static.urdf i pokazuje model tego manipulatora w `rviz` oraz uruchamia potrzebne usługi.



#### Komunikacja

![](http://i.imgur.com/xjBva6v.png)

Graf ten nie pokazuje usług.