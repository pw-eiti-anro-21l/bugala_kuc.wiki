# Zbudowanie
`colcon build --packages-select lab3`

# Uruchomienie
Aby uruchomic program, nalezy uzyc podanych komend:
`ros2 launch lab3 lab3.launch.py` - uruchomienie wizualizacji robota i panelu sterujacego stawami w programie rviz

`ros2 launch lab3 nonkdl.launch.py` - uruchomienie wizualizacji koncowki, ktorej polozenie zostalo wyliczone **bez uzycia** biblioteki KDL

`ros2 launch lab3 kdl.launch.py` - uruchomienie wizualizacji koncowki, ktorej polozenie zostalo wyliczone **z uzyciem** biblioteki KDL


# Pozostale pliki zrodlowe:
## /lab3
`nonkdl_dkin.py` - wezel rozwiazujacy kinematyke prosta narzedzia **bez uzycia** biblioteki KDL

`kdl_dkin.py` - wezel rozwiazujacy kiinematyke prosta narzedzia **z uzyciem** biblioteki KDL

## /urdf
`dh_table.csv` - plik zawierajacy tablice D-H robota, ustalona konwencja zapisu

`robot_lab2.urdf.xml` - zapis konstrukcji naszego robota w notacji _urdf_ (z poprzedniego zadania)

`robot_lab2.rviz` - plik uruchamiany w programie rviz (reprezentacja robota), zmodyfikowany o dodanie wyswietlanych osi zwiazanych z narzedziem robota dla wezlow kdl_dkin i nonkdl_dkin


# Testy
Krótsze osie na końcówce robota odpowiadają wizualizacji działania Node'a Kdl, a dłuższe i grubsze osie odpowiadają węzłowi Kdl.<br/>

![Zrzut ekranu 2021-04-26 o 10 37 00](https://user-images.githubusercontent.com/80012865/116054379-e5b58980-a67b-11eb-8f8e-5656cbd2555b.png)
![Zrzut ekranu 2021-04-26 o 10 37 44](https://user-images.githubusercontent.com/80012865/116054568-15fd2800-a67c-11eb-9412-c751ad6480dc.png)

# Schemat komunikacji
![Zrzut ekranu 2021-04-26 o 10 39 11](https://user-images.githubusercontent.com/80012865/116054703-3b8a3180-a67c-11eb-92e7-269ab3c1f377.png)
