# HRMS (Human Resource Management System)

A comprehensive Human Resource Management System built with Angular 17 frontend and Spring Boot backend.

## 🏗️ Architecture

### Frontend
- **Framework**: Angular 17
- **UI Libraries**: Angular Material, PrimeNG, Bootstrap 5
- **Charts**: Chart.js with ng2-charts
- **Styling**: Angular Material themes, FontAwesome icons
- **Build Tool**: Angular CLI 17
- **Runtime**: Node.js 18

### Backend
- **Framework**: Spring Boot 3.5.0
- **Language**: Java 17
- **Database**: MySQL 8.0
- **Security**: Spring Security with JWT
- **Documentation**: OpenAPI/Swagger
- **Build Tool**: Maven 3.9+

## 🚀 Quick Start with Docker

### Prerequisites
- Docker & Docker Compose installed
- Git installed
- 2 EC2 instances (t3.medium+ recommended)

### Frontend Deployment (EC2 Instance 1)
```bash
# Clone repository
git clone <your-repo-url>
cd hrms_deployment/frontend

# Update backend IP in nginx.conf
sed -i 's/BACKEND_HOST/YOUR_BACKEND_IP/g' nginx.conf

# Deploy frontend
docker-compose up -d

# Access application
# http://YOUR_FRONTEND_INSTANCE_IP
```

### Backend Deployment (EC2 Instance 2)
```bash
# Clone repository
git clone <your-repo-url>
cd hrms_deployment/Backend_hrms

# Configure environment variables
cp .env.example .env
# Edit .env with your database credentials

# Deploy backend with MySQL
docker-compose up -d

# Verify deployment
curl http://localhost:8080/actuator/health
```

## 🔧 Development Setup

### Frontend Development
```bash
cd frontend
npm install
npm start
# Application runs on http://localhost:4200
```

### Backend Development
```bash
cd Backend_hrms
./mvnw spring-boot:run
# Application runs on http://localhost:8080
```

## 📁 Project Structure

```
hrms_deployment/
├── frontend/                 # Angular 17 Frontend
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/   # UI Components
│   │   │   ├── services/     # API Services
│   │   │   └── auths/        # Authentication
│   │   └── assets/           # Static Assets
│   ├── dockerfile            # Frontend Docker Configuration
│   ├── docker-compose.yml    # Frontend Deployment
│   └── nginx.conf           # Nginx Configuration
│
├── Backend_hrms/            # Spring Boot Backend
│   ├── src/main/java/com/quantumsoft/
│   │   ├── controller/      # REST Controllers
│   │   ├── service/         # Business Logic
│   │   ├── repository/      # Data Access
│   │   └── model/           # Entity Models
│   ├── attendance_reports/
│   │   └── dockerfile       # Backend Docker Configuration
│   ├── docker-compose.yml   # Backend + MySQL Deployment
│   └── pom.xml             # Maven Configuration
│
├── mysql-init/              # Database Initialization
└── DEPLOYMENT_GUIDE.md     # Detailed Deployment Instructions
```

## 🎯 Features

### Core Modules
- **Employee Management**: Complete employee lifecycle
- **Attendance Tracking**: Real-time attendance monitoring
- **Leave Management**: Leave requests and approvals
- **Payroll Processing**: Salary calculations and payslips
- **Performance Reviews**: Employee evaluations
- **Document Management**: File uploads and storage

### Key Features
- **Multi-role Access**: HR, Manager, Employee, Finance dashboards
- **Real-time Notifications**: WebSocket-based updates
- **Reports & Analytics**: Comprehensive reporting system
- **Document Generation**: PDF reports and payslips
- **Audit Logging**: Complete activity tracking

## 🔐 Security

- JWT-based authentication
- Role-based access control (RBAC)
- CORS configuration for cross-origin requests
- Input validation and sanitization
- Secure file upload handling

## 📊 API Documentation

Once backend is running, access Swagger UI at:
`http://YOUR_BACKEND_IP:8080/swagger-ui.html`

## 🔧 Configuration

### Environment Variables

#### Backend (.env)
```env
SPRING_PROFILES_ACTIVE=prod
SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/hrms_db
SPRING_DATASOURCE_USERNAME=hrms_user
SPRING_DATASOURCE_PASSWORD=your_password
MYSQL_ROOT_PASSWORD=root_password
MYSQL_DATABASE=hrms_db
```

#### Frontend (nginx.conf)
Update `BACKEND_HOST` with your backend instance IP address.

## 🚢 Deployment Options

### Option 1: Separate EC2 Instances (Recommended)
- Frontend: Nginx + Angular (Port 80)
- Backend: Spring Boot + MySQL (Port 8080)
- See [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) for detailed instructions

### Option 2: Single Instance
```bash
# Deploy both frontend and backend on same instance
# Update docker-compose files accordingly
```

### Option 3: AWS ECS/EKS
- Container orchestration for production workloads
- Auto-scaling and load balancing
- Managed database with RDS

## 🔍 Monitoring & Logging

### Health Checks
```bash
# Backend health
curl http://backend-ip:8080/actuator/health

# Frontend health
curl http://frontend-ip/

# Container status
docker ps
```

### Logs
```bash
# View application logs
docker logs hrms-backend
docker logs hrms-frontend

# Follow logs in real-time
docker logs -f hrms-backend
```

## 🛠️ Maintenance

### Updates
```bash
# Pull latest changes
git pull origin main

# Rebuild containers
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

### Backup
```bash
# Database backup
docker exec hrms-mysql mysqldump -u root -p hrms_db > backup.sql

# Restore database
docker exec -i hrms-mysql mysql -u root -p hrms_db < backup.sql
```

## 🚨 Troubleshooting

### Common Issues

1. **Frontend can't connect to backend**
   - Check nginx.conf backend IP configuration
   - Verify security groups allow traffic on port 8080
   - Ensure backend container is running

2. **Database connection errors**
   - Check MySQL container status
   - Verify database credentials
   - Check network connectivity between containers

3. **Build failures**
   - Clear Docker cache: `docker system prune -a`
   - Check available disk space
   - Verify all dependencies are accessible

### Useful Commands
```bash
# Check container resource usage
docker stats

# Access container shell
docker exec -it hrms-backend bash
docker exec -it hrms-mysql bash

# View detailed container info
docker inspect hrms-backend
```

## 📞 Support

For deployment support and troubleshooting:
1. Check [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)
2. Review container logs
3. Verify security group configurations
4. Check AWS CloudWatch metrics

## 🔄 CI/CD Integration

Recommended pipeline:
1. Code commit triggers build
2. Docker images pushed to ECR
3. ECS/EKS deployment updates
4. Health checks and rollback if needed

## 📈 Performance Optimization

### Frontend
- Angular production build optimization
- Nginx gzip compression
- Static asset caching
- Lazy loading modules

### Backend
- JVM tuning for container environment
- Database connection pooling
- API response caching
- Horizontal scaling with load balancer

## 🔮 Future Enhancements

- Kubernetes deployment manifests
- AWS CDK/Terraform infrastructure as code
- Multi-environment support (dev/staging/prod)
- Enhanced monitoring with Prometheus/Grafana
- Automated testing pipeline

---

**Version**: 1.0.0  
**Last Updated**: January 2025  
**Maintainer**: QuantumSoft Team