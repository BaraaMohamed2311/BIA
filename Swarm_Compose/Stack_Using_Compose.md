## 🔨 Building Images

```bash
docker build  --build-arg NODE_ENV=local -t local_server:latest -f Dockerfile.backend .

docker build -t local_client:latest -f Dockerfile.frontend .

```

## 🚀 Deploy Stack

```bash
docker stack deploy -c docker-compose.yml mystack
```