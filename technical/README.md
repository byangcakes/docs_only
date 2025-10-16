# Technical Documentation

This section provides technical information about MCiSmartSpace for IT administrators, developers, and technical support staff. It covers system architecture, installation, configuration, and maintenance procedures.

## Overview

MCiSmartSpace is a web-based room and equipment management system built with modern web technologies and designed for educational institutions. The system provides role-based access control, real-time room management, equipment tracking, and comprehensive reporting capabilities.

## System Architecture

### Technology Stack
- **Backend**: PHP 7.4+ with MySQL 5.7+/8.0+
- **Frontend**: HTML5, CSS3 (Bootstrap 4/5), JavaScript (ES6+)
- **Database**: MySQL with InnoDB storage engine
- **Web Server**: Apache 2.4+ or Nginx 1.18+
- **PWA Support**: Service Worker for offline capabilities
- **Email**: SendGrid integration for notifications
- **Cloud Ready**: Azure MySQL compatible

### Core Components
- **Authentication System**: Multi-role login with session management
- **Reservation Engine**: Real-time room booking and approval workflow
- **Equipment Management**: QR code-based issue reporting and tracking
- **User Management**: Role-based access control and department organization
- **Notification System**: Email alerts and in-system messaging
- **Reporting Engine**: Usage analytics and administrative reports

### Security Features
- **Rate Limiting**: Login attempt protection (15-minute lockout)
- **Session Management**: 30-minute timeout with IP/User-Agent validation
- **Password Security**: bcrypt hashing for most roles
- **SQL Injection Protection**: Prepared statements throughout
- **CSRF Protection**: Token-based form protection
- **Secure Sessions**: HTTPOnly and Secure cookie flags

## Database Schema

### User Tables
- **`roles`**: System role definitions (Registrar, Admin, Teacher, Student)
- **`registrar`**: System-wide administrators
- **`dept_admin`**: Department-level administrators
- **`teacher`**: Faculty members
- **`student`**: Student accounts with penalty system

### Room Management
- **`buildings`**: Physical building information
- **`rooms`**: Room details, capacity, and equipment
- **`room_requests`**: Booking requests with approval workflow
- **`room_maintenance`**: Maintenance scheduling and tracking

### Equipment System
- **`equipment`**: Equipment type definitions
- **`equipment_units`**: Individual equipment instances
- **`equipment_issues`**: Issue reports and tracking

### Additional Tables
- **Activity logs**: Audit trail for system actions
- **Penalty system**: Student violation tracking
- **Email queue**: Notification management

## Installation Requirements

### Server Requirements
- **Operating System**: Linux (Ubuntu 20.04+, CentOS 8+) or Windows Server 2019+
- **Web Server**: Apache 2.4+ or Nginx 1.18+
- **PHP**: Version 7.4 or higher (8.0+ recommended)
- **Database**: MySQL 5.7+ or 8.0+ (MariaDB 10.3+ compatible)
- **Memory**: 2 GB RAM minimum, 4 GB recommended
- **Storage**: 10 GB minimum, SSD recommended
- **Network**: Reliable internet connection for email services

### PHP Extensions Required
- **mysqli**: Database connectivity
- **pdo_mysql**: Alternative database interface
- **session**: Session management
- **json**: JSON data handling
- **curl**: External API communication
- **mbstring**: Multi-byte string handling
- **openssl**: Secure communications
- **gd** or **imagick**: Image processing (for QR codes)

### Client Requirements
- **Modern web browsers**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **JavaScript enabled**: Required for all interactive features
- **Cookies enabled**: Required for authentication
- **Mobile devices**: iOS 14+, Android 8.0+ for QR scanning

## Configuration

### Environment Variables
```bash
# Database Configuration
DB_HOST=localhost
DB_USER=smartspace_user
DB_PASS=secure_password
DB_NAME=smartspace

# Email Configuration (SendGrid)
SENDGRID_API_KEY=your_sendgrid_api_key
FROM_EMAIL=noreply@yourdomain.com
FROM_NAME=MCiSmartSpace

# Security Configuration
SESSION_TIMEOUT=1800
RATE_LIMIT_ATTEMPTS=5
RATE_LIMIT_WINDOW=900

# Application Settings
APP_URL=https://smartspace.yourdomain.com
APP_NAME=MCiSmartSpace
TIMEZONE=UTC
```

### Database Configuration
The main database connection is configured in `/auth/dbh.inc.php`:
- Supports both local and Azure MySQL
- SSL connection with fallback to non-SSL
- Connection pooling and error handling
- UTF-8 character set support

### Web Server Configuration

**Apache Configuration:**
```apache
<VirtualHost *:443>
    ServerName smartspace.yourdomain.com
    DocumentRoot /var/www/smartspace
    
    SSLEngine on
    SSLCertificateFile /path/to/certificate.crt
    SSLCertificateKeyFile /path/to/private.key
    
    <Directory /var/www/smartspace>
        AllowOverride All
        Require all granted
    </Directory>
    
    # Security headers
    Header always set X-Content-Type-Options nosniff
    Header always set X-Frame-Options DENY
    Header always set X-XSS-Protection "1; mode=block"
</VirtualHost>
```

**Nginx Configuration:**
```nginx
server {
    listen 443 ssl http2;
    server_name smartspace.yourdomain.com;
    root /var/www/smartspace;
    index index.php index.html;
    
    ssl_certificate /path/to/certificate.crt;
    ssl_certificate_key /path/to/private.key;
    
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
    
    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
    
    # Security headers
    add_header X-Content-Type-Options nosniff;
    add_header X-Frame-Options DENY;
    add_header X-XSS-Protection "1; mode=block";
}
```

## Security Implementation

### Authentication Flow
1. **User Login**: Email/password validation against role-specific tables
2. **Session Creation**: Secure session with IP and User-Agent binding
3. **Rate Limiting**: Failed attempt tracking with temporary lockouts
4. **Session Validation**: Continuous validation of session integrity
5. **Automatic Logout**: Session timeout after 30 minutes of inactivity

### Password Security
- **bcrypt Hashing**: Used for all user roles except registrar
- **Salt Generation**: Automatic salt generation for each password
- **Password Policies**: Configurable complexity requirements
- **Reset Mechanism**: Secure password reset through administrators

**Security Issue**: Registrar passwords are stored in plain text (line 35 in `auth/login.php`). This should be migrated to bcrypt hashing.

### Data Protection
- **SQL Injection Prevention**: All database queries use prepared statements
- **XSS Protection**: Input sanitization and output encoding
- **CSRF Protection**: Token-based form validation
- **Session Security**: Secure, HTTPOnly cookies with appropriate expiration

## API Documentation

### Equipment API
**Endpoint**: `/users/api/get_equipment_details.php`
**Method**: GET
**Parameters**: `unit_id` (equipment unit identifier)
**Response**: JSON with equipment details or error message

**Example Response:**
```json
{
    "success": true,
    "data": {
        "equipment_name": "Projector",
        "room_name": "Room 101",
        "building_name": "Main Building",
        "equipment_category": "Audio/Visual"
    }
}
```

### Testing Endpoint
**Endpoint**: `/test_equipment_api.php`
**Purpose**: Validate API functionality and equipment data retrieval
**Usage**: Append `?unit_id=X` to test specific equipment units

## Deployment

### Production Deployment Checklist
- [ ] **Server Setup**: Configure web server and PHP
- [ ] **Database Setup**: Create database and import schema
- [ ] **File Permissions**: Set appropriate file and directory permissions
- [ ] **SSL Certificate**: Install and configure HTTPS
- [ ] **Environment Variables**: Set production configuration
- [ ] **Email Configuration**: Configure SendGrid or SMTP
- [ ] **Backup System**: Implement automated backups
- [ ] **Monitoring**: Set up system and application monitoring
- [ ] **Security Hardening**: Apply security best practices
- [ ] **Performance Optimization**: Configure caching and optimization

### Azure Deployment
The system is designed for Azure deployment with:
- **Azure Database for MySQL**: Cloud database service
- **Azure App Service**: Web application hosting
- **Azure Storage**: File storage for uploads
- **Azure Monitor**: Application monitoring and logging

### Docker Deployment
A containerized deployment option using:
- **Web Container**: PHP-FPM with Nginx
- **Database Container**: MySQL 8.0
- **Volume Mounts**: Persistent data storage
- **Environment Configuration**: Docker Compose setup

## Maintenance and Monitoring

### Regular Maintenance Tasks
- **Database Optimization**: Weekly index optimization and cleanup
- **Log Rotation**: Daily log file management
- **Backup Verification**: Daily backup integrity checks
- **Security Updates**: Monthly system and application updates
- **Performance Monitoring**: Continuous performance metrics

### Monitoring Points
- **Application Performance**: Response times and error rates
- **Database Performance**: Query performance and connection pools
- **System Resources**: CPU, memory, and disk usage
- **Security Events**: Failed logins and suspicious activity
- **User Activity**: Usage patterns and system adoption

### Backup Strategy
- **Database Backups**: Daily full backups with point-in-time recovery
- **File Backups**: Daily backup of application files and uploads
- **Configuration Backups**: Version-controlled configuration files
- **Disaster Recovery**: Documented recovery procedures

## Development

### Development Environment Setup
1. **Local Server**: XAMPP, WAMP, or LAMP stack
2. **Database**: MySQL with imported schema
3. **Configuration**: Development environment variables
4. **Testing**: Local testing with sample data

### Code Structure
```
/
├── auth/                 # Authentication and database
├── middleware/           # Security and session management
├── users/               # Student and teacher interfaces
├── department-admin/    # Administrator dashboard
├── registrar/          # System administration
├── public/             # Static assets
├── database/           # Schema and migrations
├── uploads/            # File uploads
└── vendors/            # Third-party libraries
```

### Customization Guidelines
- **Branding**: Update logos and colors in `/public/css/`
- **Email Templates**: Modify templates in `/department-admin/includes/`
- **Policies**: Update business rules in respective modules
- **Features**: Add new functionality following existing patterns

## Troubleshooting

### Common Issues
- **Database Connection**: Check credentials and network connectivity
- **Session Problems**: Verify session configuration and storage
- **Email Delivery**: Validate SendGrid configuration and API keys
- **Performance Issues**: Monitor database queries and server resources
- **Permission Errors**: Check file and directory permissions

### Debugging Tools
- **Error Logs**: PHP error logs and application logs
- **Database Logs**: MySQL slow query and error logs
- **Network Tools**: Connection testing and API validation
- **Browser Tools**: Developer console for client-side issues

### Support Resources
- **System Logs**: Centralized logging for troubleshooting
- **Documentation**: Comprehensive technical documentation
- **Community**: Developer forums and knowledge base
- **Professional Support**: Available for complex issues

---

## Quick Reference

### Key Files
- **`/auth/dbh.inc.php`**: Database connection
- **`/auth/login.php`**: Authentication logic
- **`/middleware/session_manager.php`**: Session handling
- **`/database/mysql5.sql`**: Database schema
- **`/test_equipment_api.php`**: API testing

### Important Directories
- **`/auth/`**: Core authentication system
- **`/middleware/`**: Security and session management
- **`/public/`**: Static assets and resources
- **`/uploads/`**: User-uploaded files
- **`/vendors/`**: Third-party libraries

### Configuration Files
- **Environment variables**: Set in system or `.env` file
- **Database config**: `/auth/dbh.inc.php`
- **Email config**: `/department-admin/config/email_config.php`
- **Web server config**: Apache/Nginx virtual host files

**For detailed implementation guides, see the specific technical documentation sections.**
