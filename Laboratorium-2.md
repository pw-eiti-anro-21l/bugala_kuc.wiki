# Uruchomienie programu

Dostępne są dwie symulacje robota - z nieruchomymi oraz z ruchomymi stawami. W celu uruchomienia reprezentacji robota w rvizie należy najpierw 'zbudować' pakiet poniższym poleceniem:
```python
colcon build --packages-select urdf_lab2b
```
Następnie uruchamiamy wybraną symulację:<br/><br/>
**Nieruchome stawy**: 
```python
ros2 launch urdf_lab2b robot_lab2.launch.py
```


**Ruchome stawy**: 
```python
ros2 launch urdf_lab2b move_robot_lab2.launch.py
```
a następnie w równoległym oknie konsoli:

```python
ros2 launch urdf_lab2b joint_publisher.launch.py
```

![Zrzut ekranu 2021-04-17 o 14 30 05](https://user-images.githubusercontent.com/80012865/115113349-26c9e180-9f8a-11eb-89be-1f03d77c76e7.png)<br/><br/>
**Schemat mechanizmu komunikacji i struktury systemu**:<br/>
![rosgraph](https://user-images.githubusercontent.com/80012865/114384409-f6033a00-9b8e-11eb-8d9d-7904b629ed3d.png)
## O manipulatorze:
![dh](https://user-images.githubusercontent.com/80178177/114378450-019f3280-9b88-11eb-9be0-b885028a6195.png)<br/>
Na podstawie tablicy DH podawanej w ustalonej przez nas konwencji, tj. w wierszach, parametry oddzielone przecinkami, oraz pliku z parametrami fizyki linków w formacie .json, plik _rpy_calculate.py_ tworzy plik urdf w formacie .xml ze wszystkimi parametrami gotowymi do prezentacji robota. Przy liczeninu parametrów xyz oraz rpy dla każdego z jointów, program zapisuje także paramtry 'length' i 'xyz' dla każdego z linków, a więc te dwie wartości nie są "na stałe" przypisane w pliku '_parts_params.json_'. Dzięki temu funkcja _link_xml_creator.py_ tworząca poszczególne reprezentacje linków w urdf czyta wszystkie potrzebne wartości z pewnego rodzaju serwera parametrów. Wykorzystaliśmy bibliotekę ElementTree do tworzenia reprezentacji jointów i linków w notacji urdf - pliki:<br/>
```python
robot_lab2_fixed.urdf.xml #plik urdf reprezentacji robota z zablokowanymi stawami
robot_lab2.urdf.xml #plik urdf reprezentacji robota z ruchomymi stawami
robot_lab2.rviz #plik rviz ze zmienionymi parametrami
```