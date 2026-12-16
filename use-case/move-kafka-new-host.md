1. Chuyển dữ liệu từ /tmp/kafka-logs trong container sang node mới
```
mkdir -p /tmp/kafka-export
docker cp kafka:/tmp/kafka-logs/. /tmp/kafka-export/
ls -la /tmp/kafka-export/

ssh root@<IP_NODE_MOI> "mkdir -p /opt/kafka/kafka_data"
scp /opt/kafka/docker-compose.yml root@<IP_NODE_MOI>:/opt/kafka/docker-compose.yml
scp -r /tmp/kafka-mig/* root@<IP_NODE_MOI>:/opt/kafka/kafka_data/
```

2. Cập nhật docker-compose.yml trên node mới (sửa IP và mount đúng đường dẫn)

Trên node mới, sửa /opt/kafka/docker-compose.yml với 2 điểm quan trọng:

Đổi 192.168.0.113 thành <IP_NODE_MOI> ở cả KAFKA_ADVERTISED_LISTENERS và KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS.

Mount ./kafka_data vào đúng /tmp/kafka-logs (hoặc thêm biến môi trường KAFKA_LOG_DIRS: "/var/lib/kafka/data" nếu giữ nguyên mount /var/lib/kafka/data).

```
services:
  kafka:
    image: apache/kafka:4.0.0
    container_name: kafka
    restart: unless-stopped
    ports:
      - "9092:9092"
      - "9093:9093"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: "broker,controller"
      KAFKA_LISTENERS: "PLAINTEXT://:9092,CONTROLLER://:9093"
      KAFKA_ADVERTISED_LISTENERS: "PLAINTEXT://<IP_NODE_MOI>:9092"
      KAFKA_CONTROLLER_LISTENER_NAMES: "CONTROLLER"
      KAFKA_CONTROLLER_QUORUM_VOTERS: "1@kafka:9093"
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: "CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT"
      KAFKA_INTER_BROKER_LISTENER_NAME: "PLAINTEXT"
      KAFKA_LOG_DIRS: "/var/lib/kafka/data"
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "true"
      KAFKA_NUM_PARTITIONS: 3
      KAFKA_DEFAULT_REPLICATION_FACTOR: 1
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      KAFKA_LOG_RETENTION_HOURS: 168
    volumes:
      - ./kafka_data:/var/lib/kafka/data

  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    container_name: kafka-ui
    ports:
      - "8081:8080"
    environment:
      - KAFKA_CLUSTERS_0_NAME=Stag-Cluster
      - KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=<IP_NODE_MOI>:9092
      - AUTH_TYPE=LOGIN_FORM
      - SPRING_SECURITY_USER_NAME=admin
      - SPRING_SECURITY_USER_PASSWORD=KafkaSTag@#2026
    depends_on:
      - kafka
    restart: unless-stopped
```

3. Phân quyền thư mục dữ liệu và khởi động trên node mới
```
cd /opt/kafka
chown -R 1000:1000 ./kafka_data
docker compose up -d
```

4. Kiểm tra
```
docker compose logs -n 40 kafka

docker exec kafka /opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server <IP_NODE_MOI>:9092 \
  --list

docker exec kafka /opt/kafka/bin/kafka-run-class.sh kafka.tools.GetOffsetShell \
  --broker-list <IP_NODE_MOI>:9092 \
  --topic staging.parrot-be.student-lesson-update
```
