# Installation Guide

This guide covers different methods to install and deploy OTP Manager.

## Deployment Methods

- **[Container Deployment](#container-deployment)** - Recommended for production
- **[Docker Compose](#docker-compose)** - Quick setup with database included
- **[Manual Installation](#manual-installation)** - Build from source
- **[Development Setup](#development-setup)** - For contributors

## Container Deployment

The easiest way to deploy OTP Manager in production.

### Prerequisites

- Docker or Podman installed
- PostgreSQL database (can be containerized)

### Using Pre-built Image

```bash
# Pull the latest image
podman pull ghcr.io/gautamkrishnar/otpshare:latest

# Or with Docker
docker pull ghcr.io/gautamkrishnar/otpshare:latest

# Run the container
podman run -d \
  --name otpshare \
  -p 3001:3001 \
  -e DB_HOST=your-db-host \
  -e DB_USER=your-db-user \
  -e DB_PASSWORD=your-db-password \
  -e DB_NAME=otpshare \
  -e JWT_SECRET=your-secret-key \
  ghcr.io/gautamkrishnar/otpshare:latest
```

### Environment Variables

Required variables:

```bash
# Database
DB_HOST=localhost          # PostgreSQL host
DB_PORT=5432              # PostgreSQL port
DB_NAME=otpshare          # Database name
DB_USER=postgres          # Database user
DB_PASSWORD=password      # Database password

# Security
JWT_SECRET=change-this    # Secret for JWT tokens
JWT_EXPIRES_IN=7d         # Token expiration

# Server
PORT=3001                 # Application port
NODE_ENV=production       # Environment mode

# Optional
FRONTEND_URL=http://localhost:3001  # For CORS
MAX_FILE_SIZE=10485760              # Max upload size (bytes)
```

### Complete Example

```bash
# Create environment file
cat > .env.prod << EOF
DB_HOST=postgres
DB_PORT=5432
DB_NAME=otpshare
DB_USER=otpshare_user
DB_PASSWORD=secure_password_here
JWT_SECRET=$(openssl rand -base64 32)
JWT_EXPIRES_IN=7d
PORT=3001
NODE_ENV=production
FRONTEND_URL=https://otp.yourdomain.com
EOF

# Run with environment file
podman run -d \
  --name otpshare \
  --env-file .env.prod \
  -p 3001:3001 \
  ghcr.io/gautamkrishnar/otpshare:latest
```

## Docker Compose

Complete setup with PostgreSQL database included.

### Prerequisites

- Docker Compose or Podman Compose

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/gautamkrishnar/otpshare.git
   cd otpshare
   ```

2. **Configure environment**
   ```bash
   cp .env.example .env
   # Edit .env with your settings
   ```

3. **Start services**
   ```bash
   # Using Podman Compose
   podman compose up -d

   # Or using Docker Compose
   docker compose up -d
   ```

4. **Check status**
   ```bash
   podman compose ps
   ```

5. **View logs**
   ```bash
   podman compose logs -f otpshare
   ```

### Docker Compose Configuration

The included `compose.yaml`:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    restart: unless-stopped

  otpshare:
    image: ghcr.io/gautamkrishnar/otpshare:latest
    ports:
      - "${PORT}:3001"
    environment:
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
      JWT_SECRET: ${JWT_SECRET}
      NODE_ENV: production
    depends_on:
      - postgres
    restart: unless-stopped

volumes:
  postgres-data:
```

### Updating

```bash
# Pull latest images
podman compose pull

# Restart services
podman compose up -d

# Or with Docker
docker compose pull
docker compose up -d
```

## Manual Installation

Build and run from source.

### Prerequisites

- Node.js >= 20.11.0
- PostgreSQL >= 14
- Yarn (via corepack)

### Installation Steps

1. **Clone repository**
   ```bash
   git clone https://github.com/gautamkrishnar/otpshare.git
   cd otpshare
   ```

2. **Enable corepack**
   ```bash
   corepack enable
   ```

3. **Install dependencies**
   ```bash
   yarn install
   ```

4. **Build shared types**
   ```bash
   yarn workspace @otpshare/shared build
   ```

5. **Configure environment**
   ```bash
   cp .env.example .env
   # Edit .env with your settings
   ```

6. **Set up database**
   ```bash
   # Create database
   createdb otpshare

   # Run migrations (automatic on first start)
   yarn workspace @otpshare/backend migrate
   ```

7. **Build for production**
   ```bash
   yarn build
   ```

8. **Start the application**
   ```bash
   yarn start
   ```

### Running as a Service

#### systemd (Linux)

Create `/etc/systemd/system/otpshare.service`:

```ini
[Unit]
Description=OTP Manager
After=network.target postgresql.service

[Service]
Type=simple
User=otpshare
WorkingDirectory=/opt/otpshare
EnvironmentFile=/opt/otpshare/.env
ExecStart=/usr/bin/yarn start
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl enable otpshare
sudo systemctl start otpshare
sudo systemctl status otpshare
```

#### PM2 (Process Manager)

```bash
# Install PM2
npm install -g pm2

# Start application
pm2 start yarn --name otpshare -- start

# Save configuration
pm2 save

# Auto-start on boot
pm2 startup
```

## Reverse Proxy Setup

### Nginx

```nginx
server {
    listen 80;
    server_name otp.yourdomain.com;

    location / {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;

        # File upload size limit
        client_max_body_size 10M;
    }
}
```

With SSL (Let's Encrypt):

```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate
sudo certbot --nginx -d otp.yourdomain.com

# Auto-renewal is configured automatically
```

### Apache

```apache
<VirtualHost *:80>
    ServerName otp.yourdomain.com

    ProxyPreserveHost On
    ProxyPass / http://localhost:3001/
    ProxyPassReverse / http://localhost:3001/

    # File upload size
    LimitRequestBody 10485760
</VirtualHost>
```

### Caddy

```caddy
otp.yourdomain.com {
    reverse_proxy localhost:3001

    # Automatic HTTPS
}
```

## Database Setup

### PostgreSQL Installation

#### Ubuntu/Debian

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

#### macOS

```bash
brew install postgresql@16
brew services start postgresql@16
```

#### Create Database and User

```sql
-- Connect to PostgreSQL
sudo -u postgres psql

-- Create user
CREATE USER otpshare_user WITH PASSWORD 'secure_password';

-- Create database
CREATE DATABASE otpshare OWNER otpshare_user;

-- Grant privileges
GRANT ALL PRIVILEGES ON DATABASE otpshare TO otpshare_user;
```

### Database Backup

```bash
# Backup
pg_dump -U otpshare_user -d otpshare -F c -f otpshare-backup.dump

# Restore
pg_restore -U otpshare_user -d otpshare -c otpshare-backup.dump
```

## First Run Setup

### Creating Admin Account

On first startup, you'll be prompted to create an admin account:

1. Access the application at `http://localhost:3001` (or your configured URL)
2. You'll see the "Create Admin Account" screen
3. Enter:
   - Username
   - Password (minimum 8 characters)
   - Confirm password
4. Click "Create Admin Account"
5. You'll be automatically logged in

### Importing Initial OTPs

1. Navigate to **Admin Dashboard > OTP Management**
2. Click **Import OTPs**
3. Follow the [Quick Import Guide](Quick-Import-Guide)

## Security Considerations

### Production Checklist

- [ ] Use a strong, random `JWT_SECRET`
- [ ] Use strong database passwords
- [ ] Enable HTTPS (use reverse proxy with SSL)
- [ ] Restrict database access (firewall rules)
- [ ] Keep the system updated
- [ ] Regular database backups
- [ ] Monitor logs for suspicious activity
- [ ] Use non-root user to run the application
- [ ] Set appropriate file permissions

### Generating Secure Secrets

```bash
# Generate JWT secret
openssl rand -base64 32

# Or
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

### Firewall Configuration

```bash
# Allow only necessary ports
sudo ufw allow 22/tcp    # SSH
sudo ufw allow 80/tcp    # HTTP
sudo ufw allow 443/tcp   # HTTPS
sudo ufw enable

# Block direct access to application port (use reverse proxy)
sudo ufw deny 3001/tcp
```

## Troubleshooting

### Container Won't Start

Check logs:
```bash
podman logs otpshare
docker logs otpshare
```

Common issues:
- Database connection failed: Check `DB_*` environment variables
- Port already in use: Change `PORT` or stop conflicting service
- Missing environment variables: Ensure all required vars are set

### Database Connection Errors

Test connection:
```bash
psql -h $DB_HOST -U $DB_USER -d $DB_NAME
```

Verify:
- PostgreSQL is running
- Database exists
- User has correct permissions
- Firewall allows connection

### Application Not Accessible

Check:
- Application is running: `curl http://localhost:3001/health`
- Port is correct: Verify `PORT` in `.env`
- Firewall allows connections
- Reverse proxy configuration (if used)

## Performance Tuning

### PostgreSQL

Edit `/etc/postgresql/*/main/postgresql.conf`:

```conf
# Increase connection limit
max_connections = 100

# Increase shared memory
shared_buffers = 256MB

# Increase work memory
work_mem = 4MB

# Enable query optimization
effective_cache_size = 1GB
```

Restart PostgreSQL:
```bash
sudo systemctl restart postgresql
```

### Application

Increase Node.js memory limit:

```bash
NODE_OPTIONS="--max-old-space-size=2048" yarn start
```

## Monitoring

### Health Check Endpoint

```bash
curl http://localhost:3001/health
```

Response:
```json
{
  "status": "ok",
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

### Log Monitoring

```bash
# Container logs
podman logs -f otpshare

# systemd logs
journalctl -u otpshare -f

# PM2 logs
pm2 logs otpshare
```

## Next Steps

- [Quick Import Guide](Quick-Import-Guide) - Import your first OTPs
- [User Management](User-Management) - Add users
- [Backup and Recovery](Backup-and-Recovery) - Set up backups

## Getting Help

- [GitHub Issues](https://github.com/gautamkrishnar/otpshare/issues)
- [GitHub Discussions](https://github.com/gautamkrishnar/otpshare/discussions)