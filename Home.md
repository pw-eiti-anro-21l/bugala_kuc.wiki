Welcome to the bugala_kuc wiki!

**Dokumentacja projektu**

Jan Kuc

Kacper Bugała

1. **Wstęp**

W tym zadaniu laboratoryjnym naszym celem było zaimplementowanie własnego pakietu  w ros2, którego funkcją miało być sterowanie węzłem (node) turtlesim przy pomocy wybranych przez nas klawiszy. Nasz pakiet miał być publisherem, który poprzez odpowiednie tematy (topic) będzie wpływać na turtlesima, który jest ich subscriberem.

2. **Implementacja programu**

Nasz pakiet _py_key_control_ publikuje na temacie _/turtle1/cmd_vel_, skąd zmiany prędkości zostały przekazywane do _turtlesim_node_, jako do swojego subscribera. Stworzony przez nas publisher nazywa się _py_key_control_pub.py_, a graf powiązań można odczytać w załączniku 1.
 Nasz pakiet został wzbogacony o parametry, takie jak: _move_forward_key_, _move_back_key_, _turn_left_key_, _turn_right_key_, które przyjmują wartości zgodne z wciskanymi przez użytkownika klawiszami, które odczytał _/key_control_. Domyślnie ustawiliśmy klawisze sterowania na i, j, k, l, lecz wszystkie je można zmienić ingerując w kod pliku _/key_control.launch.py_ w widocznym i intuicyjnym miejscu. Wciśnięcie klawisza odpowiadającego parametrowi _move_forward_key_ ustala prędkość liniową tak, aby robot poruszał się jednostajnie do przodu. Analogicznie z _move_back_key_. Klawisze _turn_left_key_ i _turn_right_key_ wpływają na prędkość kątową, i obracają stojącego w miejsu żółwia w odpowiednią stronę.

3. **Uruchomienie pakietu**

Aby uruchomić pakiet, należy korzystając z terminala udać się do folderu _/bugala_kuc/py_key_control/launch_ i użyć polecenia _ros2 launch key_control.launch.py_
Jeśli użytkownik zmieniał swoje preferencje sterowania w pliku _/key_control.launch.py_, to przed uruchomieniem programu należy użyć komendy _colcon build_, aby wprowadzone przez nas zmiany znalazły odpowiedź w wykorzystywanym pakiecie.
Aby zajrzeć do parametrów pakietu, należy użyć komendy _ros2 param list_. Wyświetli ona dostępne parametry węzła _/key_control_ stworzone przez nas, a także domyślne węzła _/turtlesim_. Przykład zamieszczony w załączniku 2.

4. **Nasze pliki**

Projekt składa się z dwóch plików w dwóch różnych folderach:
Jeden odpowiada za uruchomienie zarówno naszego węzła jak i _turtlesim_node_, którym zamierzamy sterować- _/bugala_kuc/py_key_control/launch.key_control.launch.py_.
Drugi zawiera kod publishera - _/bugala_kuc/py_key_control/py_key_control/py_key_control_pub.py_
