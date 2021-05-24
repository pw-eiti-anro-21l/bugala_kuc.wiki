# Laboratorium 4

# Zbudowanie
`colcon build --packages-select lab4_interfaces`

`colcon build --packages-select lab4`

# Uruchomienie
Aby uruchomić program, należy użyć podanych komend:
## wersja __jint__
`ros2 launch lab4 lab4.launch.py` - uruchomienie wizualizacji robota w programie rviz oraz joint_state_publisher

`ros2 launch lab4 jint.launch.py` - uruchomienie service dla węzła interpolującego trajektorię w przestrzeni konfiguracyjnej

`ros2 run lab4 jint_client <joint_0_1_sv> <joint_1_2_sv> <joint_2_3_sv> <time> <method> ext` - uruchomienie client'a węzła interpolującego trajektorię w przestrzeni konfiguracyjnej

## Wersja __oint__
`ros2 launch lab4 lab4.launch.py` - uruchomienie wizualizacji robota w programie rviz oraz joint_state_publisher

`ros2 launch lab4 oint.launch.py` - uruchomienie service dla węzła interpolującego układ w przestrzeni operacyjnej

`ros2 run lab4 oint_client <set_x> <set_y> <set_z> <roll> <pitch> <yaw> <time> <method>` - uruchomienie client'a węzła interpolującego układ w przestrzeni operacyjnej


Dla wersji __oint__, po uruchomieniu programu RViz należy skorzystać z opcji _add_ w prawym dolnym rogu, a następnie dodać _oint_pose_ z zakładki _by topic_. Pozwoli to nam zwizualizować ruch końcówki robota w programie.
# Pozostale pliki zrodlowe:
## /lab4
`jint.py` - service węzła interpolującego trajektorię w przestrzeni konfiguracyjnej

`oint.py` - service interpolującego układ w przestrzeni operacyjnej

`jcmd.py` - client węzła interpolującego trajektorię w przestrzeni konfiguracyjnej

`ocmd.py` - client interpolującego układ w przestrzeni operacyjnej

## /urdf
`robot_lab2.urdf.xml` - zapis konstrukcji naszego robota w notacji _urdf_ (z poprzedniego zadania)

`robot_lab2.rviz` - plik uruchamiany w programie rviz (reprezentacja robota)

## /lab4_interfaces
`Interpolation.srv` - plik będący customowym servicem wykorzystywanym podczas komunikacji z węzłem jint
`OInterpolation.srv` - plik będący customowym servicem wykorzystywanym podczas komunikacji z węzłem oint
Dzięki wyżej wymienionym plikom możemy uruchamiać np. jint_client zadając odpowiednie parametry interpolacji.

Struktura pliku `Interpolation.srv`:
 
`float64 joint_0_1_sv   #set value każdego stawu`</br>

`float64 joint_1_2_sv`</br>   

`float64 joint_2_3_sv`</br>

`float64 time      #czas interpolacji`</br>

`string method    #metoda interpolacji`</br>

`string output`


Struktura pliku `OInterpolation.srv`:
 
`float64 x_sv   #set value współrzędnych xyz`</br>

`float64 y_sv`</br>   

`float64 z_sv`</br>

`float64 roll_sv   #set value współrzędnych rpy`</br>

`float64 pitch_sv`</br>   

`float64 yaw_sv`</br>

`float64 time      #czas interpolacji`</br>

`string method    #metoda interpolacji`</br>

`string version #nalezy podac ext`</br>



`string output`

## Metody interpolacji
__Interpolacja liniowa__

W wersji podstawowej zastosowaliśmy interpolację liniową, a więc prędkość końcówki robota była stała podczas trwania całego procesu interpolacji.

__Interpolacja trapezowa__ 

W wersji rozszerzonej zastosowaliśmy interpolację trapezową.
Interpolacja ta polega na ustaleniu zmiennych prędkości poruszania się stawów. Początkowo, prędkość jednostajnie rośnie od 0 (wartości początkowej) do wartości maksymalnej. Następnie przez ustalony okres czasu wartość maksymalna prędkości jest podtrzymywana, aby ostatecznie przejść do fazy zwalniania - prędkość zmniejszana jest również liniowo. Taka interpolacja jest bardziej zbliżona do rzeczywistych warunków. 

Czas w którym prędkości końcówki rośnie liniowo: od początku do 0.25 czasu trwania ruchu.
Czas w którym prędkości końcówki jest stała: od 0.25 do 0.75 czasu trwania ruchu.
Czas w którym prędkości końcówki maleje liniowo: od 0.75 czasu trwania ruchu do końca.

Po testach ustaliliśmy powyższe czasy, a następnie wyliczyliśmy jaki jest stosunek maksymalnej prędkości przy interpolacji trapezowej wzgledem interpolacji liniowej.

Poprawność interpolacji położenia stawów dla jint, możemy sprawdzić wpisując w nowe okno konsoli polecenie:

`ros2 topic echo /joint_states`

## Zrzuty ekranu

Struktura komunikacji dla jint:
![rosgraph1](https://user-images.githubusercontent.com/80012865/119233002-4b841c80-bb27-11eb-8076-881c4d2aa427.png)

Struktura komunikacji dla oint:
![rosgraph3](https://user-images.githubusercontent.com/80012865/119233027-68b8eb00-bb27-11eb-866a-1425028c0574.png)

Przykładowy efekt interpolacji dla oint:
![Zrzut ekranu 2021-05-22 o 21 14 43](https://user-images.githubusercontent.com/80012865/119278879-6a1e0c80-bc28-11eb-8dca-4cef6e149177.png)

## Wykresy

Przebieg pozycji stawów dla interpolacji liniowej (set values: 1.1 -0.6 1):
![Zrzut ekranu 2021-05-24 o 13 16 42](https://user-images.githubusercontent.com/80012865/119341104-b0f51c00-bc93-11eb-8bcb-b6e39ad41b7b.png)

Przebieg pozycji stawów dla interpolacji trapezowej (set values: 1.1 -0.6 1):
![Zrzut ekranu 2021-05-24 o 13 21 54](https://user-images.githubusercontent.com/80012865/119341196-c79b7300-bc93-11eb-93db-357589e193e4.png)