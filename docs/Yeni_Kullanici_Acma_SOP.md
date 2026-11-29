# SOP-01: Active Directory Yeni Kullanıcı Hesabı Oluşturma Prosedürü

* **Doküman Kodu:** SOP-AD-001
* **Hedef Ortam:** `husmek.local` Active Directory Domain Services
* **Sorumlu Birim:** IT Helpdesk / Sistem Destek

---

## 1. Amaç ve Kapsam
Bu prosedür, işe yeni başlayan personelin kurumsal ağ kaynaklarına En Az Yetki Prensibi (Principle of Least Privilege) doğrultusunda erişebilmesi için Active Directory üzerinde standart kullanıcı hesabı oluşturulması adımlarını tanımlar.

## 2. Ön Koşullar
* İnsan Kaynakları (İK) veya birim yöneticisi tarafından onaylanmış talep kaydı (Ticket).
* Personelin Ad-Soyad, Departman (`IT`, `Finance`) ve Unvan bilgileri.
* Domain Admin veya Account Operators yetkisine sahip yönetici hesabı.

## 3. Uygulama Adımları

### A. Organizational Unit (OU) ve Kullanıcı Hesabı Oluşturma
1. **DC01** üzerinde **Active Directory Users and Computers** (`dsa.msc`) konsolunu açın.
2. Personelin görev yapacağı departmana ait OU'yu (`OU=IT,DC=husmek,DC=local` veya `OU=Finance,DC=husmek,DC=local`) seçin.
3. Sağ tık -> **New** -> **User** adımlarını izleyin:
   * **User logon name:** `ad.soyad` formatında (Türkçe karakter kullanmadan, örn: `ayse.kaya`) tanımlayın.
4. Geçici ilk parolayı belirleyin (kurumsal parola politikası gereği minimum **10 karakter** ve karmaşıklık şartını sağlamalıdır).
5. **User must change password at next logon** kutucuğunu işaretli bırakın.

### B. Güvenlik Grubu (RBAC) Ataması
1. Oluşturulan kullanıcı hesabına çift tıklayın ve **Member Of** sekmesine geçin.
2. **Add** butonuna tıklayarak ilgili departman güvenlik grubunu (örn: `GRP-Finance`) ekleyin.
   * *Not:* Bu atama, kullanıcının yalnızca yetkili olduğu departman paylaşımlarına (`\\DC01\Finance$`) erişmesini sağlar.

## 4. Doğrulama ve Kapanış
* Yeni oluşturulan hesapla bir istemci makineden (`CLIENT01`) ilk oturum açma ve parola değiştirme testi yapılır.
* Kullanıcı bilgileri güvenli kanal üzerinden personele iletilir ve talep kaydı kapatılır.
