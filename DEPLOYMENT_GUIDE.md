# HRMS Deployment Guide - Separate EC2 Instances

## Architecture Overview

This guide covers deploying the HRMS application using separate EC2 instances for frontend and backend components.

### Components:
- **Frontend**: Angular 17 application served via Nginx
- **Backend**: Spring Boot application with Java 17
- **Database**: MySQL 8.0 (can be on backend instance or separate RDS)

## Prerequisites

### AWS Requirements:
- 2 EC2 instances (minimum t3.medium recommended)
- Security Groups configured properly
- Key Pair for SSH access
- Optional: RDS MySQL instance

### Software Requirements:
- Docker & Docker Compose
- Git
- AWS CLI (optional)

## EC2 Instance Setup

### Security Group Configuration

#### Frontend Instance Security Group:
```
Inbound Rules:
- HTTP: Port 80 from 0.0.0.0/0
- HTTPS: Port 443 from 0.0.0.0/0 (if using SSL)
- SSH: Port 22 from your IP
```

#### Backend Instance Security Group:
```
Inbound Rules:
- API: Port 8080 from Frontend Instance Security Group
- MySQL: Port 3306 from Frontend Instance (if MySQL on same instance)
- SSH: Port 22 from your IP
```

## Instance Specifications

### Frontend Instance (t3.medium minimum):
- **CPU**: 2 vCPUs
- **RAM**: 4 GB
- **Storage**: 20 GB GP3
- **OS**: Amazon Linux 2 or Ubuntu 20.04+

### Backend Instance (t3.large recommended):
- **CPU**: 2-4 vCPUs
- **RAM**: 8 GB
- **Storage**: 30 GB GP3
- **OS**: Amazon Linux 2 or Ubuntu 20.04+

## Deployment Steps

### 1. Backend Instance Setup

#### 1.1 Connect to Backend Instance
```bash
ssh -i your-key.pem ec2-user@BACKEND_INSTANCE_IP
```

#### 1.2 Install Dependencies
```bash
# For Amazon Linux 2
sudo yum update -y
sudo yum install -y docker git
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -a -G docker ec2-user

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Logout and login again for group changes
exit
ssh -i your-key.pem ec2-user@BACKEND_INSTANCE_IP
```

#### 1.3 Clone and Deploy Backend
```bash
git clone https://github.com/your-repo/hrms_deployment.git
cd hrms_deployment/Backend_hrms

# Update environment variables in docker-compose.yml
vim docker-compose.yml

# Deploy with MySQL on same instance
docker-compose up -d

# OR deploy standalone (if using external MySQL/RDS)
docker-compose -f docker-compose.standalone.yml up -d
```

#### 1.4 Verify Backend Deployment
```bash
docker ps
curl http://localhost:8080/api/health
```

### 2. Frontend Instance Setup

#### 2.1 Connect to Frontend Instance
```bash
ssh -i your-key.pem ec2-user@FRONTEND_INSTANCE_IP
```

#### 2.2 Install Dependencies
```bash
# Same as backend instance
sudo yum update -y
sudo yum install -y docker git
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -a -G docker ec2-user

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Logout and login again
exit
ssh -i your-key.pem ec2-user@FRONTEND_INSTANCE_IP
```

#### 2.3 Clone and Configure Frontend
```bash
git clone https://github.com/your-repo/hrms_deployment.git
cd hrms_deployment/frontend

# Update nginx.conf with backend instance IP
sed -i 's/BACKEND_HOST/BACKEND_INSTANCE_PRIVATE_IP/g' nginx.conf

# Deploy frontend
docker-compose up -d
```

#### 2.4 Verify Frontend Deployment
```bash
docker ps
curl http://localhost
```

## Configuration Details

### Environment Variables

#### Backend (.env file):
```env
SPRING_PROFILES_ACTIVE=prod
SPRING_DATASOURCE_URL=jdbc:mysql://mysql-host:3306/hrms_db
SPRING_DATASOURCE_USERNAME=hrms_user
SPRING_DATASOURCE_PASSWORD=secure_password_here
MYSQL_ROOT_PASSWORD=root_secure_password
MYSQL_DATABASE=hrms_db
MYSQL_USER=hrms_user
MYSQL_PASSWORD=secure_password_here
```

#### Frontend Configuration:
Update `nginx.conf` to point to your backend instance IP address.

### SSL Configuration (Optional)

#### For Frontend with Let's Encrypt:
```bash
# Install Certbot
sudo yum install -y certbot

# Get SSL certificate
sudo certbot certonly --standalone -d your-domain.com

# Update nginx.conf for SSL
# Add volume mount in docker-compose.yml for certificates
```

## Monitoring and Maintenance

### Health Checks
```bash
# Backend health
curl http://BACKEND_IP:8080/actuator/health

# Frontend health
curl http://FRONTEND_IP/

# Container status
docker ps
docker logs hrms-backend
docker logs hrms-frontend
```

### Backup Strategy
```bash
# Database backup
docker exec hrms-mysql mysqldump -u root -p hrms_db > backup_$(date +%Y%m%d).sql

# Application logs
docker logs hrms-backend > backend_logs_$(date +%Y%m%d).log
```

### Updates and Scaling
```bash
# Pull latest changes
git pull origin main

# Rebuild and redeploy
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

## Troubleshooting

### Common Issues:

1. **Connection Refused**
   - Check security groups
   - Verify ports are open
   - Check docker container status

2. **Database Connection Issues**
   - Verify MySQL container is running
   - Check connection strings
   - Ensure proper networking between containers

3. **Frontend Not Loading**
   - Check nginx configuration
   - Verify backend API endpoints
   - Check browser console for errors

### Useful Commands:
```bash
# View logs
docker logs -f hrms-backend
docker logs -f hrms-frontend

# Access containers
docker exec -it hrms-backend bash
docker exec -it hrms-mysql mysql -u root -p

# Check resource usage
docker stats
```

## Cost Optimization

### Instance Sizing:
- Start with smaller instances and scale up based on usage
- Use Auto Scaling Groups for production
- Consider Reserved Instances for predictable workloads

### Storage:
- Use GP3 volumes for better cost/performance
- Implement log rotation
- Regular backup cleanup

## Security Best Practices

1. **Network Security**:
   - Use private subnets for backend
   - Implement WAF for frontend
   - Regular security updates

2. **Access Control**:
   - Rotate SSH keys regularly
   - Use IAM roles instead of access keys
   - Implement proper authentication

3. **Data Protection**:
   - Encrypt data at rest
   - Use SSL/TLS for data in transit
   - Regular security audits

## Support and Maintenance

For ongoing support:
- Monitor CloudWatch metrics
- Set up CloudWatch alarms
- Implement centralized logging
- Regular backup testing
