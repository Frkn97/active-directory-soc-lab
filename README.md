# Active Directory Enterprise Lab & SOC Incident Analysis (`husmek.local`)

## 📌 Proje Özeti
Bu proje, kurumsal bir Windows ağ ortamının sıfırdan inşa edilmesini, Group Policy (GPO) ile sistem sıkılaştırma (hardening) ve denetim (auditing) politikalarının uygulanmasını, ardından gerçekleştirilen bir **Brute-Force / Yetkisiz Erişim** saldırısının **Windows Security Event Log** kayıtları üzerinden SOC L1 analisti bakış açısıyla tespit edilmesini kapsamaktadır.

---

## 🏗️ Laboratuvar Mimarisi ve Ağ Topolojisi
Ortam, Fedora Linux üzerinde **QEMU/KVM (`virt-manager`)** sanallaştırma altyapısı kullanılarak izole bir sanal ağ (`192.168.50.0/24`) içerisinde kurulmuştur:

| Bileşen | Rol | İşletim Sistemi | IP Adresi |
| :--- | :--- | :--- | :--- |
| **DC01** | Domain Controller, DNS, DHCP, File Server | Windows Server 2022 | `192.168.50.10` (Statik) |
| **CLIENT01** | Domain Üyesi İş İstasyonu | Windows 10 Pro | `192.168.50.100` (DHCP) |
| **Gateway** | İzole Sanal Ağ Ağ Geçidi (`ad-lab-net`) | Linux KVM Bridge | `192.168.50.1` |

---

## ⚙️ Uygulanan Yapılandırmalar ve Güvenlik Sıkılaştırma (Hardening)

1. **Kurumsal OU ve RBAC (Rol Tabanlı Erişim Kontrolü) Yapısı:**
   * `IT`, `Finance` ve `Workstations` Organizational Unit (OU) hiyerarşisi oluşturuldu.
   * Departman bazlı güvenlik grubu (`GRP-Finance`) ve kullanıcı hesapları (`ahmet.husmek`, `ayse.kaya`) yapılandırıldı.
   * `\\DC01\Finance$` gizli ağ paylaşımı oluşturularak yalnızca `GRP-Finance` üyelerine erişim izni tanımlandı.

2. **Group Policy (GPO) ve Parola Politikaları:**
   * **Parola & Hesap Kilitleme Politikası:** Minimum parola uzunluğu **10 karakter**, hesap kilitleme eşiği **5 hatalı deneme** (15 dakika kilitleme süresi) olarak yapılandırıldı.
   * **İş İstasyonu Sıkılaştırma (`GPO-Workstation-Hardening`):** Standart kullanıcıların Windows Kayıt Defteri düzenleyicisine (`regedit.exe`) erişimi engellendi.
   * **Gelişmiş Denetim Kayıtları (Audit Policy):** `Logon/Logoff`, `Account Logon` ve `Detailed Tracking` kategorileri için hem *Success* hem *Failure* loglaması aktif edildi.

![OU ve Group Policy Mimarisi](screenshots/00-ou-gpo-architecture.png)

---

## 🚨 Saldırı Simülasyonu ve SOC Log Analizi

### 1. Politika ve Erişim Kontrolü Doğrulaması (`CLIENT01`)
* `HUSMEK\ahmet.husmek` (IT) kullanıcısı ile `gpupdate /force` sonrası GPO kurallarının istemciye uygulandığı doğrulandı.
* `dir \\DC01\Finance$` komutu ile yetkisiz klasör erişimi test edildi ve `Access is denied` yanıtı alındı.

![GPO ve RBAC Erişim Kontrolü Testi](screenshots/04-rbac-access-denied.png)

### 2. SMB Brute-Force Simülasyonu ve Tespiti
* `CLIENT01` (`192.168.50.100`) üzerinden `HUSMEK\ayse.kaya` hesabına yönelik ardışık hatalı SMB kimlik doğrulama (`IPC$`) denemeleri gerçekleştirildi (`System error 1326`).
* **Event ID 4740 (Account Lockout):** 5. hatalı denemenin hemen ardından GPO hesap kilitleme politikasının tetiklenerek `ayse.kaya` hesabını otomatik olarak kilitlediği doğrulandı.

![Event ID 4740 Hesap Kilitleme](screenshots/01-event-4740-account-lockout.png)

* **Event ID 4625 (Audit Failure - Logon):** Ardışık hatalı kimlik doğrulama denemelerinin `CLIENT01.husmek.local` üzerinden geldiği tespit edildi.

![Event ID 4625 Log Analizi](screenshots/02-event-4625-bruteforce-log.png)

* **Event ID 4625 (Task Category: Account Lockout):** Kilitlenme sonrası gelen denemenin hesap kilidi nedeniyle reddedildiği doğrulandı.

![Event ID 4625 Account Lockout Detayı](screenshots/03-event-4625-lockout-detail.png)

---

## 🛠️ Kullanılan Teknolojiler ve Araçlar
* **Sanallaştırma:** QEMU/KVM, `virt-manager`
* **Sistem & Kimlik Yönetimi:** Active Directory Domain Services (AD DS), DNS, DHCP, Group Policy Management (`GPMC`), PowerShell
* **Log Analizi & Tespit:** Windows Event Viewer (`Security Logs` — Event ID `4625`, `4740`, `4688`)

---

## 📋 Standart Operasyon Prosedürleri (SOP)
Kurumsal IT destek ve SOC olay müdahale süreçleri için hazırlanan operasyonel dokümanlar:
* [SOP-01: Yeni Kullanıcı Hesabı Oluşturma Prosedürü](docs/Yeni_Kullanici_Acma_SOP.md)
* [SOP-02: Kilitlenen Kullanıcı Hesabı İnceleme ve Kilit Açma Prosedürü](docs/Hesap_Kilidi_Acma_SOP.md)
