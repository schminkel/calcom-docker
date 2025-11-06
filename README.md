# Cal.com Docker Setup

## Commands to Manage the Services

```bash
# create .env file
cp .env.example .env
```

```bash
# Start the services
docker-compose up -d
```

```bash
# Stop the services
docker-compose down
```

```bash
# Reset database (WARNING: deletes all data)
docker-compose down
rm -rf ./data/postgres/*
```

## Accessing the Application

http://localhost:3000
