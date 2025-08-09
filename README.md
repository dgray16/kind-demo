## Create
```shell
kind create cluster --config cluster.yml
```

## Copy files to control-plan container
```shell
docker cp postgresql/. kind-control-plane:/postgresql
```

```shell
docker cp pgadmin4/. kind-control-plane:/pgadmin4
```

## Apply K8S configuration
```shell
docker exec kind-control-plane kubectl apply -f postgresql/postgresql-secret.yml
```
```shell
docker exec kind-control-plane kubectl apply -f postgresql/postgresql.yml
```

```shell
docker exec kind-control-plane kubectl apply -f pgadmin4/pgadmin4-secret.yml
```
```shell
docker exec kind-control-plane kubectl apply -f pgadmin4/pgadmin4.yml
```

## PgAdmin4
```shell
curl http://127.0.0.1
```

## Delete
```shell
kind delete cluster
```