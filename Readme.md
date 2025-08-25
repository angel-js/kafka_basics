# 🐳 Kafka Local con KRaft (sin Zookeeper)

Este proyecto levanta **Apache Kafka** en tu máquina local usando **Docker** en modo **KRaft** (sin necesidad de Zookeeper).  
Ideal para aprender y probar Kafka desde cero.

---

## 📦 Requisitos
- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

---

### 🚀 Pasos para levantar Kafka
## Levantar kafka

```
docker compose up -d
```

## Verificar que este corriendo el contenedor
```
docker ps
```

## Acceder al contenedor
```
docker exec -it kafka bash
```

## Acceder a la carpeta
```
/opt/bitnami/kafka/bin/
```

## Crear un topico
```
kafka-topics.sh --create \
  --topic test-topic \
  --bootstrap-server localhost:9092 \
  --partitions 1 \
  --replication-factor 1
```

## listar los topicos creados
```
kafka-topics.sh --list --bootstrap-server localhost:9092
```

## Enviar un mensaje 
```
kafka-console-producer.sh \
  --topic test-topic \
  --bootstrap-server localhost:9092
```

## Leer un mensaje 
```
kafka-console-consumer.sh \
  --topic test-topic \
  --from-beginning \
  --bootstrap-server localhost:9092
```