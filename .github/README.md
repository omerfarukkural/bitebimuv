# Bitebimuv GitHub Actions

Bu repository GitHub Actions kullanarak Bitebimuv WordPress sitesinin otomatik deployment ve test süreçlerini yönetir.

## 🚀 Mevcut Workflow'lar

### 1. Deploy Workflow (`deploy.yml`)
**Tetikleyiciler:**
- `main` branch'e push
- `production` branch'e push  
- Manuel tetikleme (workflow_dispatch)

**İşlevler:**
- ✅ PHP syntax kontrolü
- ✅ WordPress plugin validasyonu
- ✅ Staging deployment
- ✅ Production deployment
- ✅ FTP file upload
- ✅ Emergency fix execution
- ✅ WhatsApp bildirimleri

### 2. WhatsApp Test Workflow (`test-whatsapp.yml`)
**Tetikleyiciler:**
- Günlük otomatik test (09:00)
- Manuel tetikleme

**İşlevler:**
- ✅ WhatsApp server durumu kontrolü
- ✅ Mesaj gönderme testi
- ✅ Bot komutları testi
- ✅ Integration health check

### 3. Security Workflow (`security.yml`)
**Tetikleyiciler:**
- Haftalık güvenlik taraması (Pazartesi 10:00)
- PHP dosyalarında değişiklik
- Manuel tetikleme

**İşlevler:**
- ✅ PHP güvenlik analizi
- ✅ WordPress best practices
- ✅ Plugin güvenlik auditi
- ✅ API key güvenliği
- ✅ File permissions kontrolü

## 🔧 Kurulum

### 1. Repository Secrets Ayarlama
```bash
# GitHub repository > Settings > Secrets and variables > Actions
FTP_USERNAME=bitebimuv@bitebimuv.org
FTP_PASSWORD=Antakya-31
OPENAI_API_KEY=sk-your-key-here
GEMINI_API_KEY=your-key-here
```

### 2. Workflow'ları Aktifleştirme
1. Bu dosyaları main branch'e push edin
2. GitHub repository > Actions sekmesinde workflow'ları görün
3. Manuel tetikleme için "Run workflow" butonunu kullanın

## 🎯 Deployment Stratejisi

### Staging Environment
- **URL**: https://staging.bitebimuv.org
- **Tetikleme**: `main` branch push
- **Test**: Otomatik test suite çalışır
- **Onay**: Otomatik deployment

### Production Environment  
- **URL**: https://bitebimuv.org
- **Tetikleme**: `production` branch push veya manuel
- **Test**: Staging'den geçmek zorunlu
- **Onay**: Manuel onay gerekebilir

## 📱 WhatsApp Integration

**Server**: 135.181.254.55:3000  
**Number**: +905316078651

**Bildirim Türleri:**
- ✅ Deployment başarılı
- ❌ Deployment başarısız  
- 🧪 Test sonuçları
- 🔒 Güvenlik uyarıları

## 🛠️ Geliştirme

### Yeni Workflow Ekleme
```yaml
name: 'Your Workflow'
on:
  push:
    branches: [ main ]

jobs:
  your-job:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: 'Your Step'
      run: echo "Hello World"
```

### Local Test
```bash
# GitHub CLI ile local test
gh workflow run deploy.yml
gh run list
gh run view [run-id]
```

## 📊 Monitoring

### GitHub Actions Dashboard
- Repository > Actions sekmesi
- Workflow run history
- Success/failure rates
- Execution times

### Logs ve Debugging
- Her step'in detaylı logları
- Artifact uploads
- Error notifications
- Performance metrics

## 🚨 Sorun Giderme

### Deployment Başarısız
1. FTP credentials'ları kontrol edin
2. File permissions'ı kontrol edin
3. Server disk space'i kontrol edin
4. Emergency fix'i manuel çalıştırın

### WhatsApp Bildirimleri Çalışmıyor
1. WhatsApp server status'unu kontrol edin
2. Phone number format'ını kontrol edin
3. Server firewall settings'i kontrol edin

### Security Warnings
1. Hardcoded secrets'ları temizleyin
2. File permissions'ı düzeltin
3. WordPress'i güncelleyin
4. Plugin'leri güncelleyin

## 🔄 Maintenance

### Düzenli Görevler
- [ ] Haftalık security scan review
- [ ] Aylık workflow performance review  
- [ ] Quarterly secrets rotation
- [ ] WordPress core updates

### Backup Strategy
- ✅ GitHub repository backup
- ✅ Database backup (Manuel)
- ✅ Files backup (FTP)
- ✅ Configuration backup

## 📈 Future Enhancements

### Roadmap
- [ ] Automated database migrations
- [ ] Performance monitoring integration
- [ ] Slack integration for notifications
- [ ] A/B testing deployment
- [ ] Blue-green deployment strategy

Bu GitHub Actions sistemi ile Bitebimuv projeniz tam otomatik bir DevOps pipeline'ına sahip olacak! 🚀
