# SOP-02: Kilitlenen Active Directory Kullanıcı Hesabı İnceleme ve Kilit Açma Prosedürü

* **Doküman Kodu:** SOP-AD-002
* **Hedef Ortam:** husmek.local Active Directory & Security Event Logs
* **Sorumlu Birim:** IT Helpdesk / SOC L1 Analisti

---

## 1. Amaç ve Kapsam
Kurumsal parola politikası gereği 5 ardışık hatalı oturum açma denemesi sonucunda kilitlenen (15 dakika lockout süresi) kullanıcı hesaplarının güvenlik açısından doğrulanması ve kilidinin güvenli biçimde açılması adımlarını kapsar.

## 2. Güvenlik Kontrolü (SOC Doğrulaması)
Hesap kilidini doğrudan açmadan önce kilidin unutulan bir paroladan mı yoksa bir Brute-Force / Password Spraying saldırısından mı kaynaklandığı kontrol edilmelidir:

1. DC01 üzerinde Event Viewer (eventvwr.msc) -> Windows Logs -> Security bölümünü açın.
2. Event ID 4740 (Account Lockout) ve 4625 (Logon Failure) kayıtlarını filtreleyin.
3. Kayıt detaylarında şu alanları kontrol edin:
   * Target Account Name: Kilitlenen kullanıcı hesabı.
   * Caller Computer Name / Source Network Address: Denemelerin geldiği kaynak cihaz IP/Host adı (örn: CLIENT01.husmek.local).
   * Sub Status: 0xC000006A (Yanlış parola) veya 0xC0000234 (Hesap kilitli).
4. Denemeler kullanıcının kendi iş istasyonundan kaynaklanıyorsa IT doğrulaması ile devam edin; bilinmeyen bir IP veya sunucudan geliyorsa SOC L2 birimine eskalasyon yapın.

## 3. Hesap Kilidi Açma Adımları

### Yöntem 1: PowerShell ile Hızlı Kilit Açma (Önerilen)
DC01 PowerShell (Admin) penceresinde aşağıdaki komutu çalıştırın:

    Unlock-ADAccount -Identity "ayse.kaya"

### Yöntem 2: Grafik Arayüz (dsa.msc) Üzerinden
1. Active Directory Users and Computers konsolunda ilgili kullanıcıyı bulun ve çift tıklayın.
2. Account sekmesine geçin.
3. Unlock account kutucuğunu işaretleyip OK butonuna tıklayın.

## 4. Doğrulama ve Kapanış
* Kullanıcıdan oturum açmayı tekrar denemesi istenir; gerekirse geçici parola sıfırlaması yapılır.
* İnceleme bulguları ve işlem zamanı talep kaydına not edilerek kayıt kapatılır.
