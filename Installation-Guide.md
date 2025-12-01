# Installation Guide

This guide covers different methods to install and deploy OTP Manager.

## Deployment Methods

- **[Container Deployment](#container-deployment)**
- **[Docker Compose](#docker-compose)**

## Container Deployment

The easiest way to deploy OTP Manager in production.

### Prerequisites

- Docker or Podman installed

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
  -v otpshare-data:/app/data \
  -e JWT_SECRET=your-secret-key \
  ghcr.io/gautamkrishnar/otpshare:latest

# To use a custom external port (e.g., 8080):
podman run -d \
  --name otpshare \
  -p 8080:3001 \
  -v otpshare-data:/app/data \
  -e JWT_SECRET=your-secret-key \
  ghcr.io/gautamkrishnar/otpshare:latest
```

**Notes**:
- The `-v otpshare-data:/app/data` mount persists the SQLite database file across container restarts
- The container always runs on port 3001 internally
- Use `-p <external-port>:3001` to map to a different external port on your host

## Docker Compose

Quick setup using Docker Compose.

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

   **Key environment variables**:
   - `EXTERNAL_PORT`: The port to expose on your host machine (default: 3001)
   - `JWT_SECRET`: Secret key for JWT token encryption (required)
   - `NODE_ENV`: Set to `production` for production deployments

   Example `.env`:
   ```env
   EXTERNAL_PORT=8080  # Change to your desired port
   JWT_SECRET=your-secret-key-here
   NODE_ENV=production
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

The SQLite database will be created automatically in the volume on first startup.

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
- [ ] Enable HTTPS (use reverse proxy with SSL)
- [ ] Keep the system updated
- [ ] Regular database backups
- [ ] Monitor logs for suspicious activity
- [ ] Use non-root user to run the application
- [ ] Set appropriate file permissions on database directory
- [ ] Secure the SQLite database file (chmod 600)

### Generating Secure Secrets

```bash
# Generate JWT secret
openssl rand -base64 32

# Or
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

## Troubleshooting

### Container Won't Start

Check logs:
```bash
podman logs otpshare
docker logs otpshare
```

Common issues:
- Port already in use: Change `EXTERNAL_PORT` in `.env` or stop conflicting service
- Missing JWT_SECRET: Set `JWT_SECRET` in `.env`
- Volume permissions: Check volume mount permissions

### Database Errors

If you encounter database errors:

- Check volume mount permissions
- Verify sufficient disk space
- Check container logs for specific error messages

### Application Not Accessible

Check:
- Application is running: `curl http://localhost:3001/api/health`
- Port is correct: Verify `EXTERNAL_PORT` in `.env` (defaults to 3001)
- Firewall allows connections
- Reverse proxy configuration (if used)

## Next Steps

- [Quick Import Guide](Quick-Import-Guide) - Import your first OTPs
- [User Management](User-Management) - Add users

## Getting Help

- [GitHub Issues](https://github.com/gautamkrishnar/otpshare/issues)
- [GitHub Discussions](https://github.com/gautamkrishnar/otpshare/discussions)
