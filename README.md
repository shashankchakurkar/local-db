# Local Database Project with Spring Boot and Liquibase

This project demonstrates database versioning using Spring Boot, PostgreSQL, and Liquibase with Docker.

## Quick Start

### 1. Start PostgreSQL Database
```bash
docker-compose up postgres -d
```

### 2. Build and Run Spring Boot Application
```bash
# Build the project
mvn clean package

# Run with Docker Compose (includes PostgreSQL)
docker-compose up --build

# OR run locally
mvn spring-boot:run
```

### 3. Verify Database Setup
Connect to PostgreSQL:
```bash
docker exec -it local-db-postgres psql -U postgres -d localdb
```

Check tables:
```sql
\dt
SELECT * FROM users;
SELECT * FROM products;
```

## Project Structure

```
src/main/resources/
├── application.properties          # Spring Boot configuration
├── liquibase.properties           # Liquibase configuration
└── db/
    └── changelog/
        ├── db.changelog-master.xml    # Master changelog file
        └── 2024/
            ├── 01-create-user-table.xml
            ├── 02-create-product-table.xml
            └── 03-insert-sample-data.xml
```

## Database Schema

### Users Table
- `id` (BIGINT, Primary Key)
- `username` (VARCHAR, Unique)
- `email` (VARCHAR, Unique)
- `password` (VARCHAR)
- `first_name` (VARCHAR)
- `last_name` (VARCHAR)
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

### Products Table
- `id` (BIGINT, Primary Key)
- `name` (VARCHAR)
- `description` (TEXT)
- `price` (DECIMAL)
- `stock_quantity` (INTEGER)
- `sku` (VARCHAR, Unique)
- `category` (VARCHAR)
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

## Liquibase Commands

### Update Database
```bash
mvn liquibase:update
```

### Rollback to Tag
```bash
mvn liquibase:rollback -Dliquibase.tag=v1.0
```

### Generate SQL Script
```bash
mvn liquibase:updateSQL
```

### List Changesets
```bash
mvn liquibase:status
```

## Docker Services

- **postgres**: PostgreSQL 15 on port 5432
- **spring-boot-app**: Spring Boot application on port 8080

## Environment Variables

- `POSTGRES_DB`: localdb
- `POSTGRES_USER`: postgres
- `POSTGRES_PASSWORD`: postgres

## Development

### Add New Changesets

1. Create new XML file in `src/main/resources/db/changelog/2024/`
2. Follow naming convention: `04-new-feature.xml`
3. Add to master changelog: `db.changelog-master.xml`
4. Run: `mvn liquibase:update`

### Database Migration Best Practices

- Always review generated SQL before applying
- Use meaningful changeSet IDs and author names
- Group related changes in the same file
- Test rollback procedures 
