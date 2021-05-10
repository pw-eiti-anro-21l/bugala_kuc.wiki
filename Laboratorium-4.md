# Laboratorium 4

# Zbudowanie
`colcon build --packages-select lab4`
`colcon build --packages-select lab4_interfaces`

# Uruchomienie
Aby uruchomić program, należy użyć podanych komend:
## wersja __jint__
`ros2 launch lab4 lab4.launch.py` - uruchomienie wizualizacji robota w programie rviz oraz joint_state_publisher

`ros2 launch lab4 jint.launch.py` - uruchomienie service dla węzła interpolującego trajektorię w przestrzeni konfiguracyjnej

`ros2 run jint_client <joint_0_1_sv> <joint_1_2_sv> <joint_2_3_sv> <time> <method>` - uruchomienie client'a węzła interpolującego trajektorię w przestrzeni konfiguracyjnej

## wersja __oint__
`ros2 launch lab4 lab4.launch.py` - uruchomienie wizualizacji robota w programie rviz oraz joint_state_publisher

`ros2 launch lab4 oint.launch.py` - uruchomienie service dla węzła interpolującego układ w przestrzeni operacyjnej

`ros2 run jint_client <joint_0_1_sv> <joint_1_2_sv> <joint_2_3_sv> <time> <method>` - uruchomienie client'a węzła interpolującego układ w przestrzeni operacyjnej

# Pozostale pliki zrodlowe:
## /lab4
`jint.py` - service węzła interpolującego trajektorię w przestrzeni konfiguracyjnej

`oint.py` - service interpolującego układ w przestrzeni operacyjnej

`jcmd.py` - client węzła interpolującego trajektorię w przestrzeni konfiguracyjnej

`ocmd.py` - client interpolującego układ w przestrzeni operacyjnej

## /urdf
`robot_lab2.urdf.xml` - zapis konstrukcji naszego robota w notacji _urdf_ (z poprzedniego zadania)

`robot_lab2.rviz` - plik uruchamiany w programie rviz (reprezentacja robota)