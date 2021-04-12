# Uruchomienie programu

Dostępne są dwie symulacje robota. Należy wejść do katalogu /launch, a następnie  uruchamiamy następującymi poleceniami:
```python
source ~/dev_ws/install/setup.bash
colcon build --symlink-install --packages-select my_urdf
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
![Robot](https://user-images.githubusercontent.com/80178177/114377371-e08a1200-9b86-11eb-8a1d-419c579038d3.png)

## O manipulatorze:
[172850197_180477450591174_1039201202777954654_n](https://user-images.githubusercontent.com/80178177/114377371-e08a1200-9b86-11eb-8a1d-419c579038d3.png)
Na podstawie tablicy DH podawanej w ustalonej przez nas konwencji, tj. w wierszach, parametry oddzielone przecinkami, oraz serwera parametrów w formacie .json, plik rpy_calculator.py tworzy plik urdf w formacie .xml ze wszystkimi parametrami gotowymi do prezentacji robota. Wykorzystaliśmy bibliotekę ElementTree do tworzenia reprezentacji jointów i linków w notacji urdf