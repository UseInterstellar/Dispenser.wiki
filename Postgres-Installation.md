# Ubuntu Installation

1. **Update package list**:
   ```bash
   sudo apt update
   ```

2. **Install PostgreSQL**:
   ```bash
   sudo apt install -y postgresql postgresql-contrib
   ```

3. **Start PostgreSQL service**:
   ```bash
   sudo systemctl start postgresql
   ```

4. **Enable PostgreSQL to start on boot**:
   ```bash
   sudo systemctl enable postgresql
   ```

5. **Access PostgreSQL as `postgres` user and create a database**:
   ```bash
   sudo -u postgres psql
   ```
   Once inside the PostgreSQL prompt, you can create a database:
   ```sql
   CREATE DATABASE dbname;
   ```
6. **Add the postgres URL to the DB**
```sql
postgresql://username:password@hostname:port/databasename
```
