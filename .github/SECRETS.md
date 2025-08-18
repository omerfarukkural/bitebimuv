# Bitebimuv GitHub Actions Secrets

Bu dosya GitHub repository'nizde ayarlamanız gereken secrets'ları listeler.

## 🔐 Gerekli Secrets

### Repository Settings > Secrets and variables > Actions'a şu secrets'ları ekleyin:

### 1. FTP Deployment Secrets
```
FTP_USERNAME=bitebimuv@bitebimuv.org
FTP_PASSWORD=Antakya-31
```

### 2. API Keys (Opsiyonel - Production için)
```
OPENAI_API_KEY=sk-your-openai-api-key-here
GEMINI_API_KEY=your-gemini-api-key-here
```

### 3. Database Secrets (Eğer database işlemleri yapılacaksa)
```
DB_HOST=localhost
DB_NAME=wordpress_db
DB_USER=db_username
DB_PASS=db_password
```

### 4. WhatsApp Integration (Opsiyonel)
```
WHATSAPP_API_TOKEN=your-whatsapp-api-token
WHATSAPP_PHONE_NUMBER=905316078651
```

## 🚀 Secrets Nasıl Eklenir?

1. GitHub repository'nizde **Settings** sekmesine gidin
2. Sol menüden **Secrets and variables** > **Actions** seçin
3. **New repository secret** butonuna tıklayın
4. Secret adını ve değerini girin
5. **Add secret** butonuna tıklayın

## 🔒 Güvenlik Notları

- ✅ Secrets asla kodda hardcode etmeyin
- ✅ Production ve staging için farklı secrets kullanın
- ✅ API key'leri düzenli olarak rotate edin
- ✅ Minimum gerekli izinlerle API key'ler oluşturun

## 📋 Environment Variables

Actions'larınızda şu environment variables kullanılabilir:

```yaml
env:
  FTP_SERVER: bitebimuv.org
  WHATSAPP_NUMBER: '+905316078651'
  WHATSAPP_SERVER: '135.181.254.55:3000'
```

## 🧪 Test Etmek İçin

1. Repository'nizde secrets'ları ayarlayın
2. `.github/workflows/deploy.yml` dosyasını main branch'e push edin
3. Actions sekmesinden workflow'un çalıştığını kontrol edin

## 🔧 Sorun Giderme

Eğer secrets çalışmıyorsa:

1. Secret adlarının tam olarak eşleştiğini kontrol edin
2. Repository'de Actions'ların aktif olduğunu kontrol edin
3. Branch protection rules'un secrets'a izin verdiğini kontrol edin
