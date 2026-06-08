# Legal Baat AI - Deployment & Operations Guide

## 📦 Deployment Environments

### Development
- **URL**: http://localhost:5173
- **Database**: Local PostgreSQL
- **Purpose**: Local development and testing

### Staging
- **URL**: https://staging.legalbaat.ai
- **Database**: Staging PostgreSQL
- **Deployment**: Automatic on `develop` branch push
- **CI/CD**: GitHub Actions

### Production
- **URL**: https://legalbaat.ai
- **Database**: Production PostgreSQL (Multi-region)
- **Deployment**: Manual via GitHub Actions after approval
- **SLA**: 99.9% uptime

---

## 🚀 Deployment Process

### Step 1: Prepare Release

```bash
# Create release branch
git checkout -b release/v1.0.0

# Update version
npm version minor

# Update CHANGELOG
# Document all changes

# Commit and push
git add .
git commit -m "chore: Release v1.0.0"
git push origin release/v1.0.0
```

### Step 2: Run Tests & Validation

```bash
# Run all tests
npm test

# Run linting
npm run lint

# Build frontend
npm run build

# Build ML services
cd ml_services && python -m pytest
```

### Step 3: Create Pull Request

```bash
# Create PR against main branch
# Require reviews from 2+ team members
# Wait for CI/CD to pass
# Address feedback
```

### Step 4: Merge to Production

```bash
# After approval, merge to main
git checkout main
git merge release/v1.0.0

# Push (triggers auto-deployment)
git push origin main

# Monitor deployment
# Access: https://legalbaat.ai
```

---

## 🐳 Docker Deployment

### Building Images

```bash
# Build ML services image
docker build -t legalbaat/ml-services:latest ./ml_services

# Build frontend image
docker build -t legalbaat/frontend:latest -f Dockerfile.frontend .

# Tag for registry
docker tag legalbaat/ml-services:latest \
  ghcr.io/yourusername/legalbaat/ml-services:latest

# Push to registry
docker push ghcr.io/yourusername/legalbaat/ml-services:latest
```

### Docker Compose Deployment

```bash
# Pull latest images
docker-compose pull

# Run with production config
docker-compose -f docker-compose.prod.yml up -d

# Verify services
docker-compose ps

# Check logs
docker-compose logs -f
```

---

## ☁️ Cloud Deployment

### AWS Deployment

```bash
# Deploy with CloudFormation
aws cloudformation create-stack \
  --stack-name legal-baat-prod \
  --template-body file://infrastructure/cloudformation.yml \
  --parameters \
    ParameterKey=Environment,ParameterValue=production \
    ParameterKey=DBPassword,ParameterValue=$DB_PASSWORD

# Monitor deployment
aws cloudformation describe-stacks \
  --stack-name legal-baat-prod
```

### Railway Deployment

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login
railway login

# Link project
railway link --project legal-baat

# Deploy
railway up --detach

# Monitor
railway logs
railway status
```

### Vercel Deployment (Frontend Only)

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel --prod

# Environment variables set in Vercel dashboard
```

---

## 🔄 Rollback Procedures

### Quick Rollback

```bash
# If deployment fails, rollback to previous version
git revert HEAD
git push origin main

# Or use deployment tool
railway rollback --to-version 1.0.0
```

### Database Rollback

```bash
# Restore from backup
pg_restore -d legal_baat_prod < backup_2024-01-15.sql

# Or use Supabase
supabase db download --project-id YOUR_ID
supabase db restore --project-id YOUR_ID < backup.sql
```

---

## 📊 Monitoring & Observability

### Application Monitoring

```javascript
// Real-time monitoring dashboard
// https://monitoring.legalbaat.ai

// Key metrics:
// - API response time (target: <200ms)
// - Error rate (target: <0.1%)
// - Database query time (target: <100ms)
// - Uptime (target: 99.9%)
```

### Logging Setup

```bash
# Access logs
docker-compose exec postgres psql legal_baat_dev

# View application logs
docker-compose logs -f frontend
docker-compose logs -f ml_services

# Centralized logging
# Send logs to ELK stack or CloudWatch
```

### Alerting

```yaml
# Alert conditions
alerts:
  - name: HighErrorRate
    condition: error_rate > 1%
    action: email, slack

  - name: DatabaseDown
    condition: db_connection_failed
    action: email, slack, pagerduty

  - name: HighLatency
    condition: api_response_time > 500ms
    action: email, slack

  - name: DiskSpaceLow
    condition: disk_usage > 80%
    action: email, slack
```

---

## 🔧 Operations Tasks

### Regular Maintenance

```bash
# Daily
- Monitor error rates
- Check database performance
- Review security alerts

# Weekly
- Review logs for anomalies
- Test backup/restore procedures
- Update dependencies

# Monthly
- Performance optimization
- Security audit
- Capacity planning

# Quarterly
- Major version upgrades
- Disaster recovery drill
- Team training updates
```

### Database Maintenance

```sql
-- Analyze tables for query optimization
ANALYZE;

-- Vacuum to reclaim space
VACUUM FULL;

-- Reindex tables
REINDEX TABLE users;
REINDEX TABLE cases;

-- Check table sizes
SELECT 
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

### Cache Management

```bash
# Redis cache status
redis-cli INFO

# Clear cache
redis-cli FLUSHALL

# Monitor cache usage
redis-cli INFO memory
```

---

## 🆘 Troubleshooting

### Common Issues & Solutions

#### Database Connection Errors

```bash
# Check database status
docker-compose logs postgres

# Verify connection string
echo $DATABASE_URL

# Restart database
docker-compose restart postgres

# Check database size
psql -d legal_baat_dev -c "SELECT pg_database.datname, pg_size_pretty(pg_database_size(pg_database.datname)) FROM pg_database ORDER BY pg_database_size(pg_database.datname) DESC;"
```

#### High API Latency

```python
# Identify slow queries
SELECT query, calls, mean_time
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;

# Create missing indexes
CREATE INDEX idx_cases_status ON cases(status);
CREATE INDEX idx_consultations_lawyer_id ON consultations(lawyer_id);
```

#### Memory Leaks

```bash
# Monitor memory usage
docker stats

# Node heap snapshot
node --inspect=0.0.0.0:9229 app.js

# Analyze with Chrome DevTools
# chrome://inspect
```

---

## 📋 Deployment Checklist

### Pre-Deployment

- [ ] All tests passing
- [ ] Code reviewed
- [ ] No hardcoded secrets
- [ ] Database migrations tested
- [ ] Changelog updated
- [ ] Version number updated
- [ ] Documentation updated

### During Deployment

- [ ] Monitor deployment progress
- [ ] Check error rates
- [ ] Verify API endpoints
- [ ] Test critical user flows
- [ ] Monitor database performance
- [ ] Check resource utilization

### Post-Deployment

- [ ] Smoke tests passed
- [ ] All services online
- [ ] Database replication OK
- [ ] Cache working
- [ ] Monitoring alerts active
- [ ] Users can login
- [ ] Transactions processing
- [ ] No error spikes

---

## 🚨 Disaster Recovery

### Backup Strategy

```bash
# Daily automated backups
0 2 * * * pg_dump legal_baat_prod > /backup/legal_baat_$(date +\%Y\%m\%d).sql

# Weekly full backups to S3
0 3 * * 0 aws s3 cp /backup/legal_baat_*.sql s3://legal-baat-backups/

# Retain 30 days of backups
find /backup -name 'legal_baat_*.sql' -mtime +30 -delete
```

### Recovery Time Objectives (RTO)

- **Critical data loss**: 1 hour
- **Service outage**: 15 minutes
- **Partial outage**: 5 minutes

### Recovery Point Objectives (RPO)

- **Database**: 1 hour
- **File storage**: 1 day
- **Configuration**: 1 day

### Disaster Recovery Drill

```bash
# Test recovery procedures monthly

# 1. Backup verification
psql < /backup/latest_backup.sql

# 2. Service startup
docker-compose -f docker-compose.prod.yml up

# 3. Health checks
curl https://api.legalbaat.ai/health
curl https://legalbaat.ai/health

# 4. Data integrity
SELECT COUNT(*) FROM users;
SELECT COUNT(*) FROM cases;
SELECT COUNT(*) FROM consultations;
```

---

## 📞 Contact & Support

### On-Call Rotation

- **On-call engineer**: Rotates weekly
- **Page**: PagerDuty
- **Response time**: 15 minutes

### Support Channels

- **Email**: support@legalbaat.ai
- **Slack**: #legal-baat-ops
- **GitHub Issues**: Bug reports
- **Status Page**: status.legalbaat.ai

---

## 📚 Additional Resources

- [Deployment Guide](./DEPLOYMENT.md)
- [Architecture Documentation](./ARCHITECTURE.md)
- [Security Guide](./SECURITY.md)
- [API Documentation](./docs/API.md)
- [Database Schema](./docs/DATABASE.md)

---

**Last Updated:** May 27, 2026
**Next Review:** June 27, 2026
