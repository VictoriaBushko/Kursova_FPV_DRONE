# Kursova_FPV_DRONE

Курсовий проєкт з дисципліни « Програмно-апаратне забезпечення систем рухомих об'єктів», група ІР-34, варіант 28. Дрон у симуляції (Gazebo Sim + ArduPilot SITL + ROS 2) сам злітає, будує карту лабіринту через SLAM, планує шлях алгоритмом A*, по черзі пролітає п'ять точок маршруту, обходить перешкоди і сідає. Карту до польоту дрон не знає, вона будується під час руху.

Автомат станів польоту (`flight_state.py` і `handlers/`) залишився з лабораторних робіт, до нього я додала стан `NAVIGATING`, планувальник і політ за маршрутом.

## Варіант 28

- маршрут R14: (5.2, -0.4), (8.1, 1.4), (8.2, 0.2), (5.8, -1.1), (5.1, 0.5), координати вказані як зсуви від старту дрона
- A*, 8 сусідів, діагональна евристика, вага h = 1.0
- безпечний відступ 0.7 м, базова швидкість 0.6 м/с
- допуск точки 0.20 м, згладжування до припинення змін
- досліджуваний параметр: базова швидкість, беру 0.4, 0.6 і 0.8 м/с

Всі параметри лежать у `config/params.yaml`.

За дозволом виклкдача точки 2 і 5 довелося перенести, бо за методичкою вони стоять на стіні або ближче за безпечний відступ:

- P2: (7.8, 1.4) -> (8.1, 1.4)
- P5: (4.0, 0.5) -> (5.1, 0.5)

## Структура

```
fpv_course/
  mission.py             автомат місії: планування, рух, перебудова, помилки
  planner.py             A* (варіанти A-D)
  grid.py                карта, розширення перешкод
  path_utils.py          згладжування, видимість, повороти
  follower.py            команди швидкості до точки
  safety.py              контроль відстані за лідаром
  metrics.py             показники польоту, запис у CSV
  transform.py           перетворення координат
  sensors.py             підписки на /map, /scan, TF
  params.py              читання параметрів ROS 2
  flight_test_node.py    вузол польоту
  handlers/              обробники станів
config/  scripts/  test/  results/
```

## Вимоги

- Ubuntu 22.04, ROS 2 Humble
- Gazebo Sim Harmonic, ArduPilot SITL з `ardupilot_gz` в `~/ardu_ws`
- slam_toolbox: `sudo apt install ros-humble-slam-toolbox`
- Python 3.10: `pip3 install numpy pytest pytest-cov`

## Збірка

Репозиторій це сам пакет, тому його клонують у `src/` воркспейсу. В мене воркспейс `~/fpv_labs`:

```bash
mkdir -p ~/fpv_labs/src
cd ~/fpv_labs/src
git clone https://github.com/VictoriaBushko/Kursova_FPV_DRONE.git fpv_course
cd ~/fpv_labs
source /opt/ros/humble/setup.bash
colcon build --symlink-install --packages-select fpv_course
```

## Запуск

Потрібні чотири термінали. Скрипти самі підключають ROS 2, тому запускати їх можна з будь-якої папки.

Термінал 1, симуляція (Gazebo, RViz, SITL):

```bash
~/fpv_labs/src/fpv_course/scripts/start_sim.sh --rviz
```

Термінал 2, SLAM:

```bash
~/fpv_labs/src/fpv_course/scripts/start_slam.sh
```

Термінал 3, перевірка системи. Запускати через 1-2 хвилини, коли в RViz з'явилась карта:

```bash
~/fpv_labs/src/fpv_course/scripts/check_system.sh
```

В кінці має бути `Успішно: 20, помилок: 0` і `T1: система готова до виконання місії`.

Термінал 4, політ:

```bash
~/fpv_labs/src/fpv_course/scripts/run_flight.sh 600 -p experiment:=T2
```

Спочатку скрипт чекає готовності ArduPilot, потім дрон злітає на 2 м, висить 30 с і летить по точках. У терміналі видно `Plan for goal N/5` для кожної точки. Увесь політ займає 2.5-4 хвилини.

Параметри скриптів:

- `start_sim.sh --rviz` відкриває ще й RViz, `--headless` запускає без вікна Gazebo
- `check_system.sh [с]` скільки секунд чекати кожну перевірку, за замовчуванням 20
- `run_flight.sh [с] [-p назва:=значення]` перший аргумент це тайм-аут очікування ArduPilot, далі параметри ROS 2, наприклад `-p base_speed:=0.8`
- `spawn_obstacle.sh X Y [назва]` ставить в Gazebo колону 0.5 x 0.5 м заввишки 3 м, X і Y це координати у світі Gazebo

Зупинка: `Ctrl+C` в терміналах польоту, SLAM і симуляції, потім

```bash
~/fpv_labs/src/fpv_course/scripts/stop_sim.sh
```

Між польотами симуляцію і SLAM треба запускати заново, щоб карта будувалась з нуля.

## Експерименти

Перед кожним сценарієм: `stop_sim.sh`, нова симуляція, новий SLAM, `check_system.sh`.

- T1, перевірка системи: `check_system.sh`
- T2, маршрут без перешкод: `run_flight.sh 600 -p experiment:=T2`
- T3, статична перешкода до зльоту: спочатку `spawn_obstacle.sh -1.0 7.3 static_wall`, потім `run_flight.sh 600 -p experiment:=T3`
- T4, перешкода під час польоту: запустити `run_flight.sh 600 -p experiment:=T4`, і коли з'явиться `Plan for goal 1/5`, в іншому терміналі виконати `spawn_obstacle.sh 2.3 4.2 dyn1`
- T5, вплив швидкості, три окремі польоти зі свіжою симуляцією:

```bash
~/fpv_labs/src/fpv_course/scripts/run_flight.sh 600 -p base_speed:=0.4 -p experiment:=T5a
~/fpv_labs/src/fpv_course/scripts/run_flight.sh 600 -p base_speed:=0.6 -p experiment:=T5b
~/fpv_labs/src/fpv_course/scripts/run_flight.sh 600 -p base_speed:=0.8 -p experiment:=T5c
```

## Результати

Після кожного польоту рядок з показниками дописується в `results/runs.csv`, траєкторія зберігається в `results/trajectories/<експеримент>.csv`, а журнал польоту в `results/trajectories/<експеримент>.log`. Папка `results/demo/` це пробні польоти, в звіт вони не входять. Журнали запусків лежать у `logs/`, в git вони не потрапляють.

## Тести

Тести не потребують ROS 2 і симулятора. Запускати треба з папки репозиторію:

```bash
cd ~/fpv_labs/src/fpv_course
python3 -m pytest test -q
```

Результат: `85 passed`.

Покриття коду:

```bash
python3 -m pytest test -q --cov=fpv_course
```

Загальне покриття 65 %. Логіка (`planner`, `grid`, `safety`, `follower`, `metrics`, `params`, `transform`) покрита на 100 %, `mission` на 98 %, `path_utils` на 99 %. Вузол польоту, `sensors.py` і `handlers/`. Вузол польоту, sensors.py і handlers/ залежать від ROS 2, тому тестами pytest вони не покриті, а перевірені польотами в симуляторі.

Інші команди:

```bash
python3 -m pytest test -v
python3 -m pytest test/test_planner.py -q
python3 -m pytest test -q -k diagonal
python3 -m pytest test -q --cov=fpv_course --cov-report=term-missing
python3 -m pytest test -q --cov=fpv_course --cov-report=html
```

Вони виводять назви тестів, запускають один файл, вибирають тести зі словом `diagonal`, показують номери непокритих рядків і створюють HTML-звіт у `htmlcov/index.html`.


## Якщо щось не працює

- `check_system.sh` пише помилку про `/map`: SLAM ще не побудував карту. Зачекай хвилину і запусти перевірку ще раз.
- `start_sim.sh` пише, що `GZ_SIM_RESOURCE_PATH` порожній: додай шлях до моделей в `~/.bashrc` за інструкцією ArduPilot для `ardupilot_gz` і відкрий новий термінал.
- `run_flight.sh` довго пише, що ArduPilot не готовий: дочекайся prearm, а якщо вийшов тайм-аут, перезапусти симуляцію.
- Лишились процеси від попереднього польоту: `stop_sim.sh`, він має надрукувати `Усе зупинено.`
- `ros2: command not found` або немає пакета `fpv_course`: виконай `source /opt/ros/humble/setup.bash` і збірку з розділу «Збірка».

## Запозичений код

З лабораторних робіт курсу узято автомат станів: `flight_state.py`, `main.py`, `flight_test_node.py` і обробники в `handlers/` (від `waiting_for_system` до `waiting_for_landing`). Я їх змінила: додала стан `NAVIGATING`, підписки на карту й лідар, публікацію швидкості та запис метрик. Решта модулів написана для цього проєкту.
