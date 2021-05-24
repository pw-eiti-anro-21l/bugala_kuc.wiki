# Laboratorium 5

# Zbudowanie
`colcon build --packages-select lab5_interfaces`

`colcon build --packages-select lab5`

# Uruchomienie
Aby uruchomić program, należy użyć podanych komend:

`ros2 launch lab5 lab5.launch.py` - uruchomienie wizualizacji robota w programie rviz oraz joint_state_publisher

`ros2 launch lab5 jint.launch.py` - uruchomienie węzła ikin rozwiązującego kinematykę odwrotną oraz service oint

`ros2 run lab5 oint_client <a> <b> <time> <method>` - uruchomienie ocmd.py - client'a oint, przyjmującego parametry do rysowania prostokąta lub elipsy

Po uruchomieniu programu RViz należy skorzystać z opcji _add_ w lewym dolnym rogu, a następnie dodać _Marker_Array_ z zakładki _by topic_. Pozwoli to nam zwizualizować ruch końcówki robota w programie.

# Pozostale pliki zrodlowe:

## /urdf
`robot_lab2.urdf.xml` - zapis konstrukcji naszego robota w notacji _urdf_ (z poprzedniego zadania)

`robot_lab2.rviz` - plik uruchamiany w programie rviz (reprezentacja robota)

`links_xyz.json` - plik z jednego z poprzednich laboratoriów, który zawiera długości poszczególnych linków, które są potrzebne do wyliczania kinematyki odwrotnej

## /lab5_interfaces
`InvKin.srv` - plik będący customowym servicem wykorzystywanym do zadawania parametrów podczas uruchamiania oint_client

struktura pliku `InvKin.srv`:
 
`float64 a   #a,b - długości boków prostokąta lub półosi elipsy`</br>

`float64 b`</br>   

`float64 time      #czas`</br>

`string method    #metoda (rectangle/ellipse)`</br>

`string output`

## metody

Obie metody zaczynaja sie od ruchu manipulatora do pozycji, od ktorej zaczniemy rysowac ksztalt. Dla ruchu po prostokacie jest to lewy dolny wierzcholek, dla elipsy punkt najbardziej wysuniety w prawo.

__Ruch po prostokącie__
W pierwszej wersji zadajemy końcówce polecenie ruchu po prostokącie. Zdecydowaliśmy, że podzielimy ten proces na 4 kroki:
- ruch w prawo o a,
- ruch do góry o b,
- ruch w lewo o a,
- ruch w dół o -b;

W obu wersjach czyli (__Ruch po prostokącie__ i __Ruch po elipsie__) interpolując ruch po danym kształcie zmieniamy tylko współrzędne __y__ i __z__ w następujący sposób:

__Prostokąt:__

`pos_y = current_position[1] + y/steps*step      #steps różni się w zależności od rysowanego aktualnie boku, y i z przyjmują wartość z: [a, b, -a, -b]`

`pos_z = current_position[2] + z/steps*step`

__Elipsa:__

Zgodnie ze analitycznym rownaniem elipsy: 

`pos_y = current_position[1] + a*cos(2*pi*step/steps)`

`pos_z = current_position[2] + b*sin(2*pi*step/steps)`

## Zrzuty ekranu:

Struktura komunikacji między węzłami:
![Zrzut ekranu 2021-05-24 o 10 03 53](https://user-images.githubusercontent.com/80012865/119322285-c7907880-bc7d-11eb-8944-c84d524d72a5.png)

Ruch końcówki po prostokącie:
![Zrzut ekranu 2021-05-24 o 10 04 17](https://user-images.githubusercontent.com/80012865/119322429-eabb2800-bc7d-11eb-9886-e713cbd6a729.png)

Ruch końcówki po elipsie:
![Zrzut ekranu 2021-05-24 o 10 13 27](https://user-images.githubusercontent.com/80012865/119322469-f27acc80-bc7d-11eb-859f-11dafcdb038f.png)

## Wykresy dla wybranych zadanych wartości parametrów figur

</br>_Wykres wartości stawów dla ruchu po prostokącie_

![Zrzut ekranu](https://user-images.githubusercontent.com/80178177/119369771-d7777f00-bcb4-11eb-965b-0cc1baf18cad.png)

</br>_Wykres wartości stawów dla ruchu po elipsie_

![image](https://user-images.githubusercontent.com/80178177/119370193-4e147c80-bcb5-11eb-9e76-5f8229013356.png)

</br>

W obu przypadkach kolory kolejno niebieski, czerwony, żółty odpowiadają stawom 0_1, 1_2, 2_3. Podążanie za obwodem zadanej figury poprzedza ruch do pozycji początkowej ruchu.

