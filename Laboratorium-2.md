# Uruchomienie programu

Dostępne są dwie symulacje robota. Należy wejść do katalogu /launch, a następnie uruchamiamy następującymi poleceniami:
```python
source /install/setup.bash #będąc w folderze z repozytorium
colcon build --symlink-install --packages-select urdf_lab2b
```

**Nieruchome stawy**: 
```python
ros2 launch robot_lab2.launch.py
```


**Ruchome stawy**: 
```python
ros2 launch move_robot_lab2.launch.py
```
a następnie w równoległym oknie konsoli:

```python
ros2 launch joint_publisher.launch.py
```
![Robot](https://user-images.githubusercontent.com/80178177/114377371-e08a1200-9b86-11eb-8a1d-419c579038d3.png)<br/><br/>
**Schemat mechanizmu komunikacji i struktury systemu**:<br/>
![rosgraph](https://user-images.githubusercontent.com/80012865/114384409-f6033a00-9b8e-11eb-8d9d-7904b629ed3d.png)
## O manipulatorze:
![dh](https://user-images.githubusercontent.com/80178177/114378450-019f3280-9b88-11eb-9be0-b885028a6195.png)<br/>
Na podstawie tablicy DH podawanej w ustalonej przez nas konwencji, tj. w wierszach, parametry oddzielone przecinkami, oraz serwera parametrów w formacie .json, plik rpy_calculate.py tworzy plik urdf w formacie .xml ze wszystkimi parametrami gotowymi do prezentacji robota. Wykorzystaliśmy bibliotekę ElementTree do tworzenia reprezentacji jointów i linków w notacji urdf - pliki:<br/>
```python
robot_lab2_fixed.urdf.xml #plik urdf reprezentacji robota z zablokowanymi stawami
robot_lab2.urdf.xml #plik urdf reprezentacji robota z ruchomymi stawami
robot_lab2.rviz #plik rviz ze zmienionymi parametrami
```