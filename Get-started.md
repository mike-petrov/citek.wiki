# Инструкция по запуску нашего приложения локально на своем компьютере
Склонировать данный репозиторий к себе на компьютер.<br/>
В командной строке открыть папку с директорией, в которой лежит репозиторий.
## Запуск react-приложения
Для запуска должен быть установлен Node.js и npm.<br/>
В командной строке вводим:<br/>
`cd frontend`<br/>
`npm install`<br/>
`npm start`<br/>
Автоматически откроется окно в браузере
## Запуск сервера(Flask)
В новой командной строке(предыдущую не закрываем):<br/>
`cd backend`<br/>

Создаем виртуальное окружение:<br/>
Для Windows:<br/>
`python3 -m venv env`<br/>
`env\Scripts\pip install -r requirements.txt`<br/>
`env\Scripts\python -m pip install pymongo[srv]`<br/>
`env\Scripts\python run.py`<br/>

Для MAC OS:<br/>
`python3 -m venv env`<br/>
`source env/bin/activate`<br/>
`pip3 install flask flask_cors pymongo dnspython`<br/>