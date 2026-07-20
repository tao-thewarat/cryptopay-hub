# Cryptopay API

Spring Boot API สำหรับระบบรับชำระเงินด้วยคริปโต ใช้ PostgreSQL เป็นฐานข้อมูล และใช้ Flyway สำหรับจัดการ database migration

## Requirements

- Java 25
- Docker และ Docker Compose
- Maven wrapper มีมาให้แล้วในโปรเจกต์ (`./mvnw`)

## วิธีรันแบบ Local

1. เปิด PostgreSQL

```bash
docker compose up -d
```

คำสั่งนี้จะเปิด PostgreSQL container ชื่อ `cryptopay-postgres` โดยใช้ค่าตาม `docker-compose.yml`

- Database: `cryptopay`
- Username: `cryptopay`
- Password: `cryptopay_secret`
- Port: `5432`

2. รันแอป

```bash
./mvnw spring-boot:run
```

แอปจะรันที่:

```text
http://localhost:8080
```

เมื่อแอปเริ่มทำงาน Flyway จะรัน migration ใน `src/main/resources/db/migration` ให้อัตโนมัติ

## ตรวจสอบว่าแอปรันอยู่

ใช้ actuator health endpoint:

```bash
curl http://localhost:8080/actuator/health
```

ถ้าปกติควรได้ผลลัพธ์ประมาณนี้:

```json
{"status":"UP"}
```

## รัน Test

เปิด PostgreSQL ไว้ก่อน แล้วรัน:

```bash
./mvnw test
```

## Build

```bash
./mvnw clean package
```

ไฟล์ build จะอยู่ใน `target/`

## ปิด Service

หยุด container:

```bash
docker compose down
```

ถ้าต้องการลบ volume ฐานข้อมูลด้วย:

```bash
docker compose down -v
```

## Config หลัก

ค่าหลักของแอปอยู่ที่:

```text
src/main/resources/application.yaml
```

ค่า default ปัจจุบัน:

- App port: `8080`
- Database URL: `jdbc:postgresql://localhost:5432/cryptopay`
- JPA DDL mode: `validate`
- Flyway: enabled
