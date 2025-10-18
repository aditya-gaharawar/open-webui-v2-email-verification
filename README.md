# OpenWebUI v2 with Email Verification System 🚀

**Enhanced OpenWebUI with a comprehensive, secure, and user-friendly email verification system. This version adds production-ready email verification with SMTP integration, maintaining all original OpenWebUI functionality while adding enterprise-grade email security.**

## ✨ Key Features

### 🛡️ **Security & Reliability**
- **Secure Token System**: SHA-256 hashed tokens, raw tokens never stored
- **Configurable Expiration**: Adjustable token lifetimes (default: 24 hours)
- **Rate Limiting**: Configurable cooldowns and automatic cleanup
- **One-Time Use**: Tokens become invalid after successful verification
- **HTTPS Protected**: All verification links require secure connections

### 📧 **Email Features**
- **SMTP Integration**: Support for Gmail, Outlook, and custom SMTP servers
- **Beautiful Templates**: Professional HTML emails with text fallbacks
- **Branding Support**: Customizable sender names and styling
- **Welcome Emails**: Automatic welcome emails after successful verification
- **Delivery Tracking**: Error handling and delivery monitoring

### 🔧 **Configuration**
- **Admin Panel**: Complete email configuration in web interface
- **Environment Variables**: All settings configurable via `.env`
- **Optional Verification**: Can be enabled/disabled per deployment
- **Multiple Providers**: Support for various SMTP configurations

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/aditya-gaharawar/open-webui-v2-email-verification.git
cd open-webui-v2-email-verification
```

### 2. Configure Email Settings

```bash
cp .env.example .env
```

Edit `.env` with your email configuration:

```bash
# SMTP Configuration
SMTP_SERVER="smtp.gmail.com"
SMTP_PORT="587"
SMTP_USERNAME="your-email@gmail.com"
SMTP_PASSWORD="your-app-password"
SMTP_USE_TLS="true"
SMTP_USE_SSL="false"
SMTP_FROM_EMAIL="noreply@yourdomain.com"
SMTP_FROM_NAME="Your OpenWebUI"

# Email Verification
EMAIL_VERIFICATION_REQUIRED="true"
EMAIL_VERIFICATION_TOKEN_EXPIRE_HOURS="24"
EMAIL_VERIFICATION_RESEND_COOLDOWN_MINUTES="5"
```

### 3. Using Docker (Recommended)

```bash
docker-compose up -d
```

## 📋 **Configuration Guide**

### Gmail Setup

1. Enable 2-Factor Authentication on your Gmail account
2. Generate an App Password in Google Account settings → Security
3. Configuration:
```bash
SMTP_SERVER="smtp.gmail.com"
SMTP_PORT="587"
SMTP_USE_TLS="true"
```

### Outlook/Office365 Setup

```bash
SMTP_SERVER="smtp.office365.com"
SMTP_PORT="587"
SMTP_USE_TLS="true"
```

## 🏗️ **Architecture**

### Database Schema

#### User Table (Enhanced)
```sql
ALTER TABLE user ADD COLUMN email_verified BOOLEAN DEFAULT false;
ALTER TABLE user ADD COLUMN email_verification_token_expires BIGINT;
```

#### Email Verification Table
```sql
CREATE TABLE email_verification (
    id VARCHAR(36) PRIMARY KEY,
    user_id VARCHAR(36) NOT NULL,
    email VARCHAR(255) NOT NULL,
    token_hash VARCHAR(64) NOT NULL UNIQUE,
    expires_at BIGINT NOT NULL,
    is_verified BOOLEAN DEFAULT false,
    verified_at BIGINT NULL,
    created_at BIGINT NOT NULL,
    updated_at BIGINT NOT NULL
);
```

### API Endpoints

#### Email Verification
- `POST /api/v1/auth/send-verification` - Send verification email
- `POST /api/v1/auth/verify-email` - Verify email with token
- `POST /api/v1/auth/resend-verification` - Resend verification email
- `GET /api/v1/auth/status` - Get verification status
- `GET /api/v1/auth/verify-email?token=xxx` - Email link verification

#### Admin Management
- `GET /api/v1/auth/admin/unverified-users` - List unverified users
- `POST /api/v1/auth/admin/cleanup-expired-tokens` - Cleanup expired tokens

## 🔄 **User Flow**

### Registration Flow
1. User signs up normally
2. If `EMAIL_VERIFICATION_REQUIRED=true`:
   - Verification email sent automatically
   - User sees verification status page
   - Limited access until verified
3. User clicks verification link in email
4. Email verified → Full access granted
5. Welcome email sent

## 🔒 **Security Considerations**

### ✅ Best Practices Implemented
- **Token Security**: Raw tokens never stored, only SHA-256 hashes
- **Rate Limiting**: Configurable cooldowns prevent abuse
- **Expiration**: Tokens expire automatically
- **HTTPS Only**: Verification links require secure connections
- **One-Time Use**: Tokens invalidated after verification

## 🐛 **Troubleshooting**

### Emails Not Sending
1. Check SMTP credentials and server settings
2. Verify network connectivity to SMTP server
3. Check email provider rate limits
4. Enable debug mode: `GLOBAL_LOG_LEVEL=debug`

## 🧪 **Testing**

### Email Testing Services
- **Mailtrap.io**: Safe email testing sandbox
- **MailHog**: Local email testing

## 📊 **Performance**

### Database Optimization
- Indexed columns for fast lookups
- Automatic cleanup of expired tokens
- Efficient token lookup via hash

### Email Delivery
- Async sending to prevent blocking
- Error handling and retry logic

## 🤝 **Contributing**

1. Fork the repository
2. Create feature branch
3. Test thoroughly with multiple SMTP providers
4. Update documentation
5. Submit pull request

## 📄 **License**

Same as original OpenWebUI license.

## 🚀 **Production Deployment**

This version is production-ready with:
- ✅ Comprehensive error handling
- ✅ Security best practices
- ✅ Scalable database design
- ✅ Professional user experience
- ✅ Admin functionality
- ✅ Detailed documentation

Deploy with confidence using Docker or your preferred deployment method!

---

*Built with ❤️ for the OpenWebUI community*
