# TokoPakSury Platform

Infrastruktur lokal untuk menjalankan TokoPakSury.

## Cara pakai
cp .env.example .env
docker compose --profile product up -d              # hanya product-db
docker compose --profile order --profile kafka up -d
docker compose --profile all up -d                  # semuanya
docker compose down                                 # stop (data tetap)
docker compose down -v                              # stop + hapus semua data

## Port
| Komponen   | Port |
|------------|------|
| product-db | 5433 |
| order-db   | 5434 |
| Kafka      | 9092 |
| Kafka UI   | 8089 |
| product-service (app) | 8081 |
| order-service (app)   | 8082 |