# Legal Baat AI - Security & Compliance Guide

## 🔒 Security Overview

This document outlines the security architecture, compliance measures, and best practices for Legal Baat AI.

---

## 1. Authentication & Authorization

### JWT Authentication Flow

```
┌─────────────┐
│   User      │
└──────┬──────┘
       │ 1. Login credentials
       ↓
┌─────────────┐     ┌──────────────┐
│ Supabase    │────→│  JWT Token   │
│   Auth      │     │ (15 min exp) │
└─────────────┘     └──────────────┘
       ↑                    │
       │ 2. Access Token    ↓
       │              ┌──────────────┐
       │              │  API Request │
       │              └──────────────┘
       │                    │
       └────────────────────┤
           3. Refresh Token  │
           (7 days exp)      ↓
                      ┌──────────────┐
                      │ New JWT      │
                      └──────────────┘
```

### Implementation

```typescript
// src/services/auth.ts
import { supabase } from '@/integrations/supabase/client';

export class AuthService {
  static async login(email: string, password: string) {
    const { data, error } = await supabase.auth.signInWithPassword({
      email,
      password,
    });
    
    if (error) throw error;
    
    // Store tokens securely
    localStorage.setItem('access_token', data.session.access_token);
    sessionStorage.setItem('refresh_token', data.session.refresh_token);
    
    return data;
  }

  static async refreshToken() {
    const refreshToken = sessionStorage.getItem('refresh_token');
    const { data, error } = await supabase.auth.refreshSession({
      refresh_token: refreshToken,
    });
    
    if (error) throw error;
    localStorage.setItem('access_token', data.session.access_token);
    
    return data.session;
  }
}
```

### Role-Based Access Control (RBAC)

```sql
-- Database RLS Policies
CREATE POLICY "users_view_own_profile" ON users
  FOR SELECT USING (auth.uid() = auth_id);

CREATE POLICY "lawyers_public_search" ON lawyers
  FOR SELECT USING (status = 'verified');

CREATE POLICY "cases_owner_access" ON cases
  FOR SELECT USING (
    auth.uid() IN (
      SELECT auth_id FROM users WHERE id = user_id
    ) OR
    auth.uid() IN (
      SELECT auth_id FROM users 
      WHERE id IN (SELECT lawyer_id FROM cases WHERE id = cases.id)
    )
  );
```

---

## 2. Data Security

### Encryption

**At Rest:**
```sql
-- PostgreSQL encryption
CREATE TABLE sensitive_data (
  id UUID PRIMARY KEY,
  data TEXT NOT NULL,
  encrypted_field TEXT NOT NULL
);

-- Enable encryption
ALTER TABLE sensitive_data 
  ENABLE ROW LEVEL SECURITY;
```

**In Transit:**
```typescript
// HTTPS only
if (import.meta.env.PROD) {
  if (!location.protocol.includes('https')) {
    location.protocol = 'https:';
  }
}

// Secure headers
headers: {
  'Strict-Transport-Security': 'max-age=31536000; includeSubDomains',
  'X-Content-Type-Options': 'nosniff',
  'X-Frame-Options': 'DENY',
  'X-XSS-Protection': '1; mode=block',
  'Content-Security-Policy': "default-src 'self'",
}
```

### Sensitive Data Handling

```typescript
// Mask sensitive data
function maskEmail(email: string): string {
  const [local, domain] = email.split('@');
  const masked = local.slice(0, 2) + '*'.repeat(local.length - 2);
  return `${masked}@${domain}`;
}

function maskPhone(phone: string): string {
  return phone.slice(0, 2) + '*'.repeat(phone.length - 4) + phone.slice(-2);
}

// Secure file handling
function sanitizeFileName(fileName: string): string {
  return fileName.replace(/[^a-zA-Z0-9._-]/g, '_');
}
```

---

## 3. API Security

### Rate Limiting

```typescript
// API rate limiting middleware
import rateLimit from 'express-rate-limit';

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per windowMs
  message: 'Too many requests, please try again later.',
  standardHeaders: true,
  legacyHeaders: false,
});

app.use('/api/', limiter);

// Stricter limits for auth endpoints
const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5, // 5 attempts
  skipSuccessfulRequests: true,
});

app.post('/api/auth/login', authLimiter, loginHandler);
```

### Input Validation

```typescript
// Zod validation
import { z } from 'zod';

const loginSchema = z.object({
  email: z.string().email('Invalid email'),
  password: z.string().min(8, 'Password too short'),
});

export async function validateLogin(data: unknown) {
  return loginSchema.parse(data);
}

// SQL injection prevention
const { data } = await supabase
  .from('users')
  .select('*')
  .eq('email', userEmail) // Parameterized query
  .single();
```

### CORS Configuration

```typescript
// src/middleware/cors.ts
const corsOptions = {
  origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
  credentials: true,
  optionsSuccessStatus: 200,
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization'],
};

app.use(cors(corsOptions));
```

---

## 4. Fraud Detection

### Anomaly Detection

```python
# ml_services/fraud_detection.py
from sklearn.ensemble import IsolationForest
import numpy as np

class FraudDetector:
    def __init__(self):
        self.model = IsolationForest(contamination=0.1)
    
    def detect_suspicious_activity(self, user_behavior: dict) -> bool:
        """
        Detect suspicious user behavior
        """
        features = [
            user_behavior['login_attempts_24h'],
            user_behavior['failed_payments'],
            user_behavior['consultation_cancellations'],
            user_behavior['high_cost_transactions'],
        ]
        
        prediction = self.model.predict([features])
        return prediction[0] == -1  # -1 indicates anomaly
    
    def calculate_fraud_score(self, user_id: str) -> float:
        """
        Calculate fraud likelihood score (0-1)
        """
        user_data = fetch_user_data(user_id)
        
        score = 0
        
        # Multiple login failures
        if user_data['failed_logins_24h'] > 3:
            score += 0.3
        
        # Unusual transaction pattern
        if user_data['avg_transaction_amount'] > user_data['historical_avg'] * 3:
            score += 0.4
        
        # Account created recently with high activity
        if user_data['account_age_days'] < 7 and user_data['consultations'] > 5:
            score += 0.3
        
        return min(score, 1.0)
```

### Review Authenticity

```python
def verify_review_authenticity(review_data: dict) -> dict:
    """
    Verify if a review is authentic using ML
    """
    review_text = review_data['comment']
    
    # Check for common spam patterns
    spam_indicators = {
        'has_external_link': bool(re.search(r'http[s]?://', review_text)),
        'repetitive_text': detect_repetition(review_text),
        'all_caps': sum(1 for c in review_text if c.isupper()) / len(review_text) > 0.5,
        'verified_consultation': review_data.get('verified_consultation', False),
    }
    
    authenticity_score = calculate_authenticity_score(spam_indicators)
    
    return {
        'is_authentic': authenticity_score > 0.7,
        'confidence': authenticity_score,
        'flags': [k for k, v in spam_indicators.items() if v],
    }
```

---

## 5. Compliance

### GDPR Compliance

```typescript
// User data export
export async function exportUserData(userId: string) {
  const user = await supabase
    .from('users')
    .select('*')
    .eq('id', userId)
    .single();
  
  const cases = await supabase
    .from('cases')
    .select('*')
    .eq('user_id', userId);
  
  const conversations = await supabase
    .from('ai_conversations')
    .select('*')
    .eq('user_id', userId);
  
  return {
    user: user.data,
    cases: cases.data,
    conversations: conversations.data,
    exported_at: new Date().toISOString(),
  };
}

// Right to be forgotten
export async function deleteUserData(userId: string) {
  // Delete user and cascade all related data
  const { error } = await supabase
    .from('users')
    .delete()
    .eq('id', userId);
  
  if (error) throw error;
  
  return { deleted_at: new Date().toISOString() };
}
```

### India Data Privacy Compliance

```sql
-- Data localization - keep data in India
-- Use AWS Mumbai region or equivalent

-- Audit logging
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY,
  user_id UUID,
  action VARCHAR NOT NULL,
  resource_type VARCHAR NOT NULL,
  resource_id UUID,
  timestamp TIMESTAMP WITH TIME ZONE,
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

-- Retention policy
CREATE POLICY "audit_logs_retention" ON audit_logs
  DELETE USING (created_at < now() - interval '7 years');
```

---

## 6. Monitoring & Logging

### Application Monitoring

```typescript
// src/utils/monitoring.ts
import * as Sentry from "@sentry/react";

// Initialize Sentry
Sentry.init({
  dsn: import.meta.env.VITE_SENTRY_DSN,
  environment: import.meta.env.MODE,
  tracesSampleRate: import.meta.env.PROD ? 0.1 : 1.0,
  integrations: [
    new Sentry.Replay({
      maskAllText: true,
      blockAllMedia: true,
    }),
  ],
});

// Capture errors
export function captureException(error: Error, context?: Record<string, any>) {
  Sentry.captureException(error, { extra: context });
}

// Capture messages
export function captureMessage(message: string, level: 'info' | 'warning' | 'error' = 'info') {
  Sentry.captureMessage(message, level);
}
```

### Logging

```python
# ml_services/logging_config.py
import logging
from python_json_logger import jsonlogger

# JSON logging for structured logs
logHandler = logging.StreamHandler()
formatter = jsonlogger.JsonFormatter()
logHandler.setFormatter(formatter)

logger = logging.getLogger()
logger.addHandler(logHandler)
logger.setLevel(logging.INFO)

# Log sensitive operations
def log_security_event(event_type: str, user_id: str, details: dict):
    logger.warning(
        f"SECURITY_EVENT",
        extra={
            "event_type": event_type,
            "user_id": user_id,
            "details": details,
            "timestamp": datetime.now().isoformat(),
        }
    )
```

---

## 7. Dependency Security

### Regular Updates

```bash
# Check for vulnerabilities
npm audit
pip check
pip install --upgrade pip
npm outdated

# Update dependencies safely
npm update
pip list --outdated

# Security patches only
npm update --depth 3
```

### Dependency Scanning

```yaml
# .github/workflows/security.yml
- name: npm audit
  run: npm audit --audit-level=moderate

- name: pip safety check
  run: |
    pip install safety
    safety check
```

---

## 8. Infrastructure Security

### Database Security

```sql
-- Create separate users with minimal permissions
CREATE USER app_user WITH PASSWORD 'secure_password';
GRANT CONNECT ON DATABASE legal_baat TO app_user;
GRANT USAGE ON SCHEMA public TO app_user;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO app_user;

-- Read-only user for analytics
CREATE USER analytics_user WITH PASSWORD 'secure_password';
GRANT SELECT ON ALL TABLES IN SCHEMA public TO analytics_user;

-- Limit connections
ALTER USER app_user CONNECTION LIMIT 100;
```

### Network Security

```yaml
# Infrastructure as Code - Terraform
resource "aws_security_group" "app" {
  name = "legal-baat-app-sg"

  # Allow HTTPS only
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # Deny direct DB access from internet
  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id]
  }

  # Allow outbound
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

---

## 9. Security Checklist

- [ ] SSL/TLS certificates installed
- [ ] HSTS enabled
- [ ] CORS properly configured
- [ ] Rate limiting implemented
- [ ] Input validation on all endpoints
- [ ] SQL injection protection
- [ ] XSS protection
- [ ] CSRF tokens enabled
- [ ] Secure password hashing (bcrypt, Argon2)
- [ ] Audit logging enabled
- [ ] Error handling without leaking sensitive info
- [ ] Dependencies up to date
- [ ] Secrets not committed to version control
- [ ] Database encryption enabled
- [ ] Backups encrypted and tested
- [ ] Security headers configured
- [ ] WAF rules implemented
- [ ] Regular security audits scheduled
- [ ] Incident response plan documented
- [ ] Data retention policies enforced

---

## 10. Incident Response

### Security Incident Response Plan

```markdown
1. **Detection** - Identify and verify the incident
2. **Containment** - Limit damage and prevent spread
3. **Investigation** - Determine root cause
4. **Eradication** - Remove malicious code/access
5. **Recovery** - Restore systems to normal operation
6. **Lessons Learned** - Document and improve processes
```

### Emergency Contacts

- Security Team: security@legalbaat.ai
- CTO: cto@legalbaat.ai
- Legal Team: legal@legalbaat.ai

---

## Resources

- [OWASP Security Guidelines](https://owasp.org/)
- [AWS Security Best Practices](https://aws.amazon.com/security/best-practices/)
- [PostgreSQL Security](https://www.postgresql.org/docs/current/sql-syntax.html)
- [Node.js Security](https://nodejs.org/en/docs/guides/security/)

---

**Last Updated:** May 27, 2026
