# Команды запуска и проверки
### Подготовка
`bash run_tools.sh python download_model.py`  

`bash run_tools.sh pytest -q tests/test_given.py`

### Генерация классов и все тесты
```
bash run_tools.sh python -m grpc_tools.protoc -Iproto \
  --python_out=. --grpc_python_out=. proto/predict.proto
```

`bash run_tools.sh pytest -q`

### Образ и том
`docker build -t hw2:model .`

`docker volume create hw2-logs`

### Контейнеры
```
docker run -d --name hw2-http --network hw2-network -p 127.0.0.1:8000:8000 \
  --mount type=bind,source="$PWD/../assets",target=/models,readonly \
  --mount type=volume,source=hw2-logs,target=/logs \
  hw2:model http 
```

```
docker run -d --name hw2-grpc --network hw2-network -p 127.0.0.1:50051:50051 \
  --mount type=bind,source="$PWD/../assets",target=/models,readonly \
  --mount type=volume,source=hw2-logs,target=/logs \
  hw2:model grpc
```

`curl http://127.0.0.1:8000/health`

`docker logs hw2-grpc`

### Сравнение ответов
```
bash run_tools.sh python check.py \
  --http http://hw2-http:8000 --grpc hw2-grpc:50051 --report state/responses.json
```

### Запись в каталог модели
```
docker exec hw2-http python -c \
  'from pathlib import Path; Path("/models/write-probe").write_text("x")'
```

### Общий журнал: request_id gRPC-ответа из state/responses.json виден из HTTP-контейнера
`docker exec hw2-http cat /logs/requests.jsonl`

### Сохранность журнала после замены контейнеров
`docker rm -f hw2-http hw2-grpc`

```
docker run -d --name hw2-http --network hw2-network -p 127.0.0.1:8000:8000 \
  --mount type=bind,source="$PWD/../assets",target=/models,readonly \
  --mount type=volume,source=hw2-logs,target=/logs \
  hw2:model http
```  

`docker exec hw2-http cat /logs/requests.jsonl`

`docker rm -f hw2-http`

### Запуск без весов (ожидается Model files missing)
`empty_dir=$(mktemp -d)`

`docker run --rm --mount type=bind,source="$empty_dir",target=/models,readonly hw2:model http`


# Выводы PyTest и клиента
![img.png](img.png)

![img_1.png](img_1.png)

![img_3.png](img_3.png)


# Ошибки из шага 3
![img_5.png](img_5.png)

![img_4.png](img_4.png)


# Описание тестов

### test_pixel_limit_boundary_accepted

- ловит ошибку на единицу в проверке пикселей: если написать >= вместо >, допустимое изображение будет отклонено

### test_gif_rejected

- ловит отсутствие проверки формата: Pillow открывает GIF без ошибок, и без проверки image.format в модель попал бы неподдерживаемый формат
