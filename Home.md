Запуск в docker через make. Проверка:
swagger http://localhost:8003
grpc-gate http://localhost:8002/inn 
POST body json 
{
    "inn": "5017096885"
}

В проекте есть клиент для теста соединения с grpc. Для локального запуска сервера и клиента:
server -grpc-server=:8081 -endpoint-port=8082 -
client -grpc-server=:8081

Проверка:
grpc-gate http://localhost:8082/inn 
POST body json 
{
    "inn": "5017096885"
}



