# Witaj na wiki do sample_turtle!

## Opis ogólny

sample_turtle to pakiet zawierający implementację węzła pozwalającego na sterowanie żółwiem. Sterowanie odbywa się za pomocą klawiszy: a, s, w, d (przy czym a - jest to obrót zółwia a lewo, d - obrót żółwia w prawo, w - przemieszczenie do przodu, s - przemieszczenie do tylu).

## Mechanizm komunikacji

[[https://github.com/tom3097/sample_turtle/blob/master/static/rosgraph.png|alt=rosgraph.jpg]]

Mechanizm komunikacji jest prosty i przedstawiony został na schemacie powyżej. Węzeł sample talker publikuje wiadomości, które następnie odbierane są przez węzeł turtle1.

## Sposób uruchomienia

W pierwszym kroku należy przekopiować pakiet do swojego katalogu roboczego. 

Następnie należy upewnić się, że skrypt znajdujący sie w katalogu scripts: sample_talker.py ma odpowiednie prawa wykonywalne. Jeśli tak nie jest należy mu je nadać. Służy do tego komenda:

<code>
chmod +x scripts/sample_talker.py
</code>

Kolejnym krokiem jest ponowne zbudowanie katalogu roboczego (ponieważ dodany został nowy pakiet) oraz dodanie go do zmiennych środowiska. Służą do tego komendy:

<code>
catkin_make
</code>

<code>
. ~/catkin_ws/devel/setup.bash
</code>

Które należy wykonać w katalogu roboczym.

W celu uruchomienia aplikacji należy wykonać komendę:

<code>roslaunch sample_turtle sample_launch.launch</code> 

## Pliki źródłowe

**scripts/sample_talker.py** - plik źródłowy zawierający implementację węzła publikującego komendy. Sposób działania jest prosty. Najpierw węzeł jest tworzony, następnie jego nazwa rejestrowana jest w przestrzeni ros. Gdy wezeł jest juz zarejestrowany, w kolejnych iteracjach będzie on nasłuchiwał na wciśnięcie klawiszy. Jeśli wciśnięty zostanie odpowiedni klawisz (czyli a, s, w, lub d), publikowana jest wiadomość odpowiednio modyfikująca położenie żółwia.


