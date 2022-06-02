## Docker環境クリア
```bash
docker-compose down -v
docker rmi $(docker images -q)
docker system prune 
# 選択肢でyを選ぶ
y
```
## Docker-compose
```bash
docker-compose up -d --build
```