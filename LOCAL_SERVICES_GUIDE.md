# Local Services Management Guide

This guide provides commands to start, stop, and manage Postgres and Keycloak services running locally on your macOS system.

## 📋 Prerequisites

- Homebrew installed
- Postgres 16 installed via Homebrew
- Keycloak downloaded and extracted locally
- Java 21 installed

## 🗄️ PostgreSQL Management

### Start PostgreSQL
```bash
# Start PostgreSQL service
brew services start postgresql@16

# Verify it's running
/opt/homebrew/opt/postgresql@16/bin/pg_isready -h 127.0.0.1 -p 5432 -d postgres
```

### Stop PostgreSQL
```bash
# Stop PostgreSQL service
brew services stop postgresql@16

# Verify it's stopped
/opt/homebrew/opt/postgresql@16/bin/pg_isready -h 127.0.0.1 -p 5432 -d postgres || echo "PostgreSQL stopped"
```

### Check PostgreSQL Status
```bash
# Check if PostgreSQL is running
brew services list | grep postgresql@16

# Test connection
/opt/homebrew/opt/postgresql@16/bin/psql -h 127.0.0.1 -U "$USER" -d postgres -c "SELECT version();"
```

### PostgreSQL Database Management
```bash
# Connect to PostgreSQL
/opt/homebrew/opt/postgresql@16/bin/psql -h 127.0.0.1 -U "$USER" -d postgres

# List databases
/opt/homebrew/opt/postgresql@16/bin/psql -h 127.0.0.1 -U "$USER" -d postgres -c "\l"

# Connect to propmatch database
/opt/homebrew/opt/postgresql@16/bin/psql -h 127.0.0.1 -U propmatch -d propmatch

# Connect to keycloak database
/opt/homebrew/opt/postgresql@16/bin/psql -h 127.0.0.1 -U propmatch -d keycloak
```

## 🔐 Keycloak Management

### Start Keycloak
```bash
# Set Java environment
export JAVA_HOME=/opt/homebrew/opt/openjdk@21
export PATH="$JAVA_HOME/bin:$PATH"

# Start Keycloak in development mode
cd /Users/maheshfalak/git/PropMatchAI/infra/.local/keycloak
KEYCLOAK_ADMIN=propmatch-admin KEYCLOAK_ADMIN_PASSWORD=PropMatchAdmin2024! ./bin/kc.sh start-dev \
  --http-port=8080 \
  --db=postgres \
  --db-url=jdbc:postgresql://127.0.0.1:5432/keycloak \
  --db-username=propmatch \
  --db-password=PropMatchAdmin2024! \
  --hostname-strict=false
```

### Stop Keycloak
```bash
# Find Keycloak process
ps aux | grep -E "(keycloak|kc\.sh)" | grep -v grep

# Kill Keycloak process (replace PID with actual process ID)
kill -TERM <PID>

# Or kill all Keycloak processes
pkill -f "kc.sh"
```

### Check Keycloak Status
```bash
# Check if Keycloak is responding
curl -sf http://localhost:8080/health/ready >/dev/null 2>&1 && echo "✅ Keycloak is ready" || echo "❌ Keycloak not responding"

# Check admin console accessibility
curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/admin && echo " - Admin console accessible"

# Test admin login
curl -s -X POST "http://localhost:8080/realms/master/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=propmatch-admin&password=PropMatchAdmin2024!&grant_type=password&client_id=admin-cli" \
  | jq -r ".access_token" | head -c 20 && echo "... (token received)"
```

## 🚀 Quick Start Scripts

### Start All Services
```bash
#!/bin/bash
echo "🚀 Starting PropMatch local services..."

# Start PostgreSQL
echo "📊 Starting PostgreSQL..."
brew services start postgresql@16
sleep 2

# Verify PostgreSQL
if /opt/homebrew/opt/postgresql@16/bin/pg_isready -h 127.0.0.1 -p 5432 -d postgres >/dev/null 2>&1; then
    echo "✅ PostgreSQL is ready"
else
    echo "❌ PostgreSQL failed to start"
    exit 1
fi

# Start Keycloak
echo "🔐 Starting Keycloak..."
export JAVA_HOME=/opt/homebrew/opt/openjdk@21
export PATH="$JAVA_HOME/bin:$PATH"

cd /Users/maheshfalak/git/PropMatchAI/infra/.local/keycloak
KEYCLOAK_ADMIN=propmatch-admin KEYCLOAK_ADMIN_PASSWORD=PropMatchAdmin2024! ./bin/kc.sh start-dev \
  --http-port=8080 \
  --db=postgres \
  --db-url=jdbc:postgresql://127.0.0.1:5432/keycloak \
  --db-username=propmatch \
  --db-password=PropMatchAdmin2024! \
  --hostname-strict=false &

# Wait for Keycloak
echo "⏳ Waiting for Keycloak to start..."
for i in {1..30}; do
    if curl -sf http://localhost:8080/health/ready >/dev/null 2>&1; then
        echo "✅ Keycloak is ready!"
        echo ""
        echo "🌐 Access URLs:"
        echo "   Admin Console: http://localhost:8080/admin"
        echo "   PropMatch Realm: http://localhost:8080/realms/propmatch"
        echo ""
        echo "👤 Admin Credentials:"
        echo "   Username: propmatch-admin"
        echo "   Password: PropMatchAdmin2024!"
        break
    else
        echo "Waiting... ($i/30)"
        sleep 2
    fi
done
```

### Stop All Services
```bash
#!/bin/bash
echo "🛑 Stopping PropMatch local services..."

# Stop Keycloak
echo "🔐 Stopping Keycloak..."
pkill -f "kc.sh" && echo "✅ Keycloak stopped" || echo "ℹ️  Keycloak was not running"

# Stop PostgreSQL
echo "📊 Stopping PostgreSQL..."
brew services stop postgresql@16 && echo "✅ PostgreSQL stopped" || echo "ℹ️  PostgreSQL was not running"

echo "🏁 All services stopped"
```

## 🔧 Troubleshooting

### PostgreSQL Issues
```bash
# Check PostgreSQL logs
tail -f /opt/homebrew/var/log/postgresql@16.log

# Restart PostgreSQL
brew services restart postgresql@16

# Check port usage
lsof -i :5432
```

### Keycloak Issues
```bash
# Check Keycloak logs (if running in foreground)
# Look for error messages in the terminal where Keycloak is running

# Check if port 8080 is in use
lsof -i :8080

# Test database connection
/opt/homebrew/opt/postgresql@16/bin/psql -h 127.0.0.1 -U propmatch -d keycloak -c "SELECT 1;"

# Rebuild Keycloak
cd /Users/maheshfalak/git/PropMatchAI/infra/.local/keycloak
export JAVA_HOME=/opt/homebrew/opt/openjdk@21
export PATH="$JAVA_HOME/bin:$PATH"
./bin/kc.sh build --db=postgres
```

### Common Issues and Solutions

1. **PostgreSQL connection refused**
   - Ensure PostgreSQL is running: `brew services start postgresql@16`
   - Check if port 5432 is available: `lsof -i :5432`

2. **Keycloak fails to start**
   - Verify Java 21 is installed: `java -version`
   - Check if port 8080 is available: `lsof -i :8080`
   - Ensure PostgreSQL is running and accessible

3. **Database doesn't exist**
   - Create databases: `/opt/homebrew/opt/postgresql@16/bin/createdb -h 127.0.0.1 -U "$USER" -O propmatch keycloak`

4. **Admin user issues**
   - Use permanent admin: `propmatch-admin` / `PropMatchAdmin2024!`
   - Temporary admin has been removed for security

## 📊 Service Status Check

### Quick Status Check
```bash
#!/bin/bash
echo "📊 PropMatch Services Status"
echo "=========================="

# PostgreSQL Status
if brew services list | grep postgresql@16 | grep -q started; then
    echo "✅ PostgreSQL: Running"
else
    echo "❌ PostgreSQL: Stopped"
fi

# Keycloak Status
if curl -sf http://localhost:8080/health/ready >/dev/null 2>&1; then
    echo "✅ Keycloak: Running"
else
    echo "❌ Keycloak: Stopped"
fi

# Port Status
echo ""
echo "🔌 Port Status:"
echo "   Port 5432 (PostgreSQL): $(lsof -i :5432 >/dev/null 2>&1 && echo "In use" || echo "Free")"
echo "   Port 8080 (Keycloak): $(lsof -i :8080 >/dev/null 2>&1 && echo "In use" || echo "Free")"
```

## 🔗 Useful URLs

- **Keycloak Admin Console:** http://localhost:8080/admin
- **PropMatch Realm:** http://localhost:8080/realms/propmatch
- **Keycloak Health Check:** http://localhost:8080/health/ready
- **PropMatch Frontend:** http://localhost:3000 (when running)

## 📝 Notes

- PostgreSQL data is stored in `/opt/homebrew/var/postgresql@16/`
- Keycloak configuration is in `/Users/maheshfalak/git/PropMatchAI/infra/.local/keycloak/`
- All services run on localhost with standard ports
- Admin credentials are stored securely in this document
- Services can be started/stopped independently

---

**Last Updated:** October 20, 2025  
**Environment:** macOS with Homebrew  
**Services:** PostgreSQL 16, Keycloak 26.4.1, Java 21
