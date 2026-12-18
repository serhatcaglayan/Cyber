# 🛡️ Sıfırdan Sektör Standardına: 180 Günlük Siber Güvenlik Eğitim Planı
**Hedef Kitle:** Yazılım Mühendisliği Yeni Mezunu (Siber Güvenlikte Sıfırdan Başlangıç)  
**Günlük Çalışma Süresi:** 2.5 – 3.5 Saat (Haftanın 6 günü yoğun + 7. gün tekrar/CTF/write-up; plan 180 tam çalışma gününe bölünmüştür)  
**Bütçe:** **\$0 (%100 Ücretsiz Platformlar ve Açık Kaynak Teknolojiler)**

---

## 1. Sektörde Geçerliliği Olan Sertifikalar ve Ücretsiz Müfredat Eşleştirmesi

Bu müfredat rastgele konulardan değil, **dünyada ve Türkiye'de İK filtrelerinden geçen ve teknik ekiplerin saygı duyduğu 7 temel sertifikanın** gerçek müfredatlarının birleşiminden oluşturulmuştur:

| Sektör Sertifikası | Kurum | Odak Alanı & Sektör Değeri | Bu Plandaki %100 Ücretsiz Eşdeğeri |
| :--- | :--- | :--- | :--- |
| **CCNA (200-301)** *(Ağ Temeli)* | Cisco | Enterprise ağ mimarisi, TCP/IP, routing, subnetting, VLAN. | **Jeremy's IT Lab (YouTube)** + **Cisco Skills for All** + **Cisco Packet Tracer** + **Wireshark** |
| **CompTIA Security+ (SY0-701)** | CompTIA | Global İK/ATS altın standardı. Kriptografi, IAM, tehditler, mimari, GRC. | **Professor Messer SY0-701 (YouTube)** + **TryHackMe (Ücretsiz Odalar)** + **CryptoHack** |
| **BSCP** *(Burp Suite Certified Practitioner)* | PortSwigger | Web AppSec & Bug Bounty alanında tartışmasız en prestijli uygulamalı sınav. | **PortSwigger Web Security Academy (%100 Ücretsiz)** + **Burp Suite Community** + **OWASP Juice Shop** |
| **eJPT / PNPT** | INE / TCM Security | Gerçekçi ağ pentesti, OSINT, Active Directory ve raporlama. | **TryHackMe (Ücretsiz)** + **TCM Security (Ücretsiz YouTube Serileri)** + **Yerel AD Lab (GOAD Lite / VirtualBox)** |
| **HTB CPTS / OSCP** *(Temel-Orta)* | Hack The Box / OffSec | Derin enumeration, privilege escalation, pivoting, kara kutu makine çözümü. | **Hack The Box (Starting Point + Ücretsiz Aktif Makineler)** + **pwn.college** + **OverTheWire** |
| **BTL1 / HTB CDSA** | Security Blue Team / HTB | SOC Analisti, SIEM, Phishing, DFIR, Log & PCAP Analizi, Threat Hunting. | **LetsDefend (Ücretsiz)** + **Blue Team Labs Online (Ücretsiz)** + **CyberDefenders (Ücretsiz)** + **Wazuh (Yerel SIEM)** + **Malware-Traffic-Analysis.net** |
| **AppSec / DevSecOps / CloudSec** | OWASP / CNCF / AWS | Yazılım mühendislerinin en hızlı öne çıktığı yüksek maaşlı alan. | **GitHub Actions** + **Semgrep / Trivy / Gitleaks / Checkov** + **KillerCoda** + **Wiz Big IAM Challenge** + **flaws.cloud** |

> **Yazılım Mühendisi Avantajı Stratejisi:** Siber güvenlikte kod okuyabilen, güvenli kod yazabilen ve otomasyon geliştirebilen mühendisler çok değerlidir. Bu planda her fazda **kendi mini güvenlik araçlarını (Python/Bash)** yazacak, bulduğun web açıklarını **kaynak kodda yamalayacak (AppSec)** ve hem saldırı (Red) hem savunma (Blue) kaslarını birlikte geliştireceksin.

---

## 2. %100 Ücretsiz Teknoloji ve Laboratuvar Kurulumu (Gün 1 Öncesi / Gün 1'de)

- **Sanallaştırma:** VirtualBox (ücretsiz) veya VMware Workstation Pro (kişisel kullanımda ücretsiz)
- **Saldırı İşletim Sistemi:** Kali Linux veya Parrot Security OS (VM imajı, ücretsiz)
- **Konteyner Lab Ortamı:** Docker Desktop / WSL2 (OWASP Juice Shop, Wazuh, crAPI için)
- **Temel Ücretsiz Araçlar:** Burp Suite Community Edition, OWASP ZAP, Wireshark, Nmap, ffuf, Nuclei, Metasploit Framework, BloodHound CE, Impacket, NetExec, Ghidra, Volatility 3, CyberChef, Semgrep, Trivy, Gitleaks, Obsidian veya VS Code (notlar için).

---

## FAZ 1 (Gün 1–30): Temeller — Linux, Ağ (CCNA Çekirdeği) ve Sistem İç Yapısı
**Hedef:** Siber güvenliğin üzerine oturduğu işletim sistemi ve ağ katmanlarını ezber değil *paket ve bellek seviyesinde* anlamak.

### Hafta 1 (Gün 1–7): Laboratuvar Kurulumu & Linux Komut Satırı Hakimiyeti
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 1** | Siber Güvenlik Kariyer Haritası, Etik (RoE) ve Lab Kurulumu | VirtualBox / VMware, Kali Linux VM, WSL2, Git | Kali VM kur, snapshot al, workspace klasörlerini (`notes/`, `writeups/`, `scripts/`, `cheatsheets/`) oluştur. |
| **Gün 2** | Linux Dosya Sistemi, İzinler (`chmod`, `chown`, SUID/SGID) | OverTheWire: Bandit (Level 0–10) | Bandit 0–10 çöz; `cheatsheets/linux-basics.md` oluştur. |
| **Gün 3** | Linux Borulama (Pipes), Metin İşleme (`grep`, `awk`, `sed`, `find`) | OverTheWire: Bandit (Level 11–20) | Bandit 11–20 çöz; log dosyası içinde IP ve hata arayan 5 tek satırlık komut yaz. |
| **Gün 4** | Linux Süreçler, Servisler (`systemd`), Cronjob, SSH & Anahtarlar | OverTheWire: Bandit (Level 21–33) | Bandit'i bitir; SSH key-based auth kur ve `sshd_config` güvenlik ayarlarını not al. |
| **Gün 5** | Bash Scripting Temelleri (Güvenlik Otomasyonu İçin) | Bash resmi dokümantasyon / Linux Journey | Verilen bir IP listesine ping atıp aktif makineleri raporlayan `scripts/ping_sweep.sh` yaz. |
| **Gün 6** | Linux Ağ Komutları (`ip`, `ss`, `netstat`, `dig`, `curl`, `nc`) | TryHackMe (Ücretsiz): Linux Fundamentals 1–3 | Netcat (`nc`) ile kendi makinende basit bir chat/port dinleyici ve banner grabber dene. |
| **Gün 7** | **Hafta 1 Tekrar & Mini Proje** | Kendi labın | `scripts/sys_audit.sh` yaz: sistemdeki SUID dosyaları, açık portları ve cronjob'ları listeleyen basit bir Linux güvenlik denetim scripti. |

### Hafta 2 (Gün 8–14): Ağ Temelleri — OSI, TCP/IP, Subnetting ve Wireshark (CCNA Çekirdeği)
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 8** | OSI Modeli & TCP/IP Yığını, Kapsülleme (Encapsulation) | Jeremy's IT Lab (CCNA Gün 1–3, YouTube) + Cisco Skills for All | OSI 7 katmanını ve her katmandaki güvenlik tehditlerini (ARP spoofing, SYN flood, SQLi vb.) eşleştiren tablo çıkar. |
| **Gün 9** | IPv4 Adresleme, CIDR ve Subnetting (Alt Ağlara Bölme) | Jeremy's IT Lab Subnetting + subnetipv4.com | 15 adet subnetting problemini kağıt/kalemle hatasız çöz; `cheatsheets/subnetting.md` yaz. |
| **Gün 10** | Ethernet, MAC, ARP, Switching & VLAN Kavramı | Jeremy's IT Lab + Cisco Packet Tracer (Ücretsiz) | Packet Tracer'da 2 VLAN'lı küçük bir şirket ağı kur, ARP tablosunun nasıl dolduğunu izle. |
| **Gün 11** | Routing, NAT, PAT, Varsayılan Ağ Geçidi ve Güvenlik Duvarı Mantığı | Jeremy's IT Lab + Packet Tracer | Packet Tracer'da iki farklı alt ağı router ile bağla ve basit bir ACL (Access Control List) yaz. |
| **Gün 12** | TCP vs UDP, 3-Way Handshake, TCP Bayrakları (SYN, ACK, RST, FIN) | Wireshark + `tcpdump` | Wireshark ile kendi HTTP/HTTPS trafiğini yakala, 3-Way Handshake ve TCP teardown paketlerini işaretle. |
| **Gün 13** | Temel Protokoller: DNS, DHCP, ICMP, SSH, SMB, RDP | Wireshark + TryHackMe (Ücretsiz): What is Networking / Intro to LAN | `dig` ve Wireshark ile DNS sorgu akışını (A, AAAA, MX, TXT, NS) paket seviyesinde incele. |
| **Gün 14** | **Hafta 2 Tekrar & Python Ağ Aracı** | Python `socket` modülü | Python ile çok iş parçacıklı (multithreaded) basit bir TCP port tarayıcı ve banner okuyucu (`scripts/py_scanner.py`) yaz. |

### Hafta 3 (Gün 15–21): Web Protokolleri, TLS/HTTPS ve Windows İç Yapısı
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 15** | HTTP/1.1 & HTTP/2 Derinlemesine: Metotlar, Başlıklar, Cookie, CORS, SOP | MDN Web Docs + TryHackMe (Ücretsiz): HTTP in Detail | `curl -v` ile farklı HTTP istekleri at; güvenlik başlıklarını (`CSP`, `HSTS`, `HttpOnly`, `SameSite`) analiz et. |
| **Gün 16** | HTTPS, TLS El Sıkışması (Handshake), Sertifikalar ve PKI | Cloudflare Learning Center + OpenSSL | OpenSSL ile kendi kendine imzalı (self-signed) CA ve sunucu sertifikası üret; Wireshark'ta TLS ClientHello incele. |
| **Gün 17** | Windows Mimarisi: NTFS, Registry, Servisler, SAM, LSASS, UAC | TryHackMe (Ücretsiz): Windows Fundamentals 1 & 2 | Kendi Windows sisteminde (sadece okuma/inceleme) `whoami /priv`, `net user`, `sc query`, Event Viewer incele. |
| **Gün 18** | PowerShell Temelleri (Güvenlik & Otomasyon Gözüyle) | Microsoft Learn (Ücretsiz PowerShell Modülleri) | PowerShell ile çalışan süreçleri, açık TCP bağlantılarını ve imzasız yürütülebilirleri listeleyen script yaz. |
| **Gün 19** | Active Directory (AD) Temelleri: Domain, Forest, GPO, Kerberos, NTLM | Microsoft Learn + TryHackMe (Ücretsiz): Active Directory Basics | Kerberos kimlik doğrulama akışını (AS-REQ, TGT, TGS, AP-REQ) kendi çiziminle (Mermaid) `notes/faz-1/kerberos.md` dosyasına dök. |
| **Gün 20** | Sanallaştırma, Docker ve Ağ İzolasyonu (Host-Only, NAT, Bridge) | Docker Docs | Docker ile izole bir bridge ağı kur, iki konteyneri haberleştir ve trafiği `tcpdump` ile dinle. |
| **Gün 21** | **Hafta 3 Tekrar & Değerlendirme** | Wireshark + Packet Tracer | Örnek bir PCAP dosyasından (Wireshark Sample Captures) HTTP kimlik bilgisi ve DNS sorgularını çıkarıp mini rapor yaz. |

### Hafta 4 (Gün 22–30): Sistem İç Yapısı, Bellek, Derleme & Güvenlik İçin Python
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 22** | İşletim Sistemi İç Yapısı: Süreç Belleği (Stack, Heap, BSS, Text) | pwn.college (Computing 101 — Ücretsiz) | C'de basit bir program derle, GDB ile bellek düzenini ve stack frame yapısını gözlemle. |
| **Gün 23** | x86-64 Assembly Okuma Temelleri (Register'lar, Call/Ret, Syscalls) | pwn.college (Assembly Crash Course — Ücretsiz) | İlk 5 pwn.college assembly egzersizini tamamla. |
| **Gün 24** | Güvenlik İçin Python: `requests`, `scapy`, `pwntools`, `regex` | Python Docs | Bir web uygulamasının HTTP güvenlik başlıklarını denetleyen `scripts/header_auditor.py` yaz. |
| **Gün 25** | Veri Kodlama ve Şifreleme Farkı (Base64, URL, Hex, UTF-8, Hash) | CyberChef (Ücretsiz, Tarayıcıda) | CyberChef ile 5 katmanlı kodlanmış bir metni çözme reçetesi (recipe) oluştur. |
| **Gün 26** | Kimlik Doğrulama Mekanizmaları: Session, JWT, OAuth 2.0, OIDC, SAML | jwt.io + OAuth.net | JWT yapısını (Header.Payload.Signature) incele; Python ile JWT çözen ve `alg: none` riskini kontrol eden script yaz. |
| **Gün 27** | Güvenlik Duvarları, IDS/IPS, WAF, Proxy ve Reverse Proxy Mimarisi | Cloudflare Learning + Cisco Skills for All | Kurumsal bir DMZ + İç Ağ + WAF + Reverse Proxy mimari diyagramı çiz ve trafik akışını açıkla. |
| **Gün 28** | Loglama Temelleri: Syslog, Linux `/var/log`, Windows Event ID'leri | TryHackMe / Microsoft Docs | Linux'ta başarısız SSH girişlerini ayrıştıran Python/Bash log analizörü (`scripts/auth_parser.py`) yaz. |
| **Gün 29** | **Faz 1 Kapsamlı Deneme Sınavı (50 Soru)** | Agent (`/quiz faz-1`) | Linux, Ağ, TCP/IP, Windows, HTTP/TLS konularından 50 soruluk senaryo sınavı (hedef: ≥ %80). |
| **Gün 30** | **Faz 1 Kapanış & Refleksiyon** | `PROGRESS.md` + Git | Tüm `cheatsheets/` ve `scripts/` dosyalarını temizle, README güncelle, Git commit at. |

---

## FAZ 2 (Gün 31–60): Siber Güvenlik Çekirdeği (CompTIA Security+ SY0-701 Müfredatı)
**Hedef:** CompTIA Security+ (SY0-701) sınavının 5 ana alanının tamamını teorik + uygulamalı olarak eksiksiz bitirmek.

### Hafta 5 (Gün 31–37): Genel Güvenlik Kavramları & Uygulamalı Kriptografi (SY0-701 Domain 1)
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 31** | CIA Üçlüsü, AAA, Zero Trust Mimarisi, Güvenlik Kontrolleri | Professor Messer SY0-701 (Domain 1.1–1.2, YouTube) | Zero Trust prensiplerini bir mikroservis yazılım mimarisine nasıl uygulayacağını yaz. |
| **Gün 32** | Değişiklik Yönetimi, Fiziksel Güvenlik, Aldatma Teknolojileri (Honeypot) | Professor Messer SY0-701 (Domain 1.3) | OpenCanary veya basit bir Python TCP honeypot çalıştırıp sahte tarama logla. |
| **Gün 33** | Simetrik Kriptografi (AES-GCM, ChaCha20, Blok Modları: ECB vs CBC vs GCM) | Professor Messer (1.4) + CryptoHack (Ücretsiz) | AES-ECB modunun neden güvensiz olduğunu (penguen örneği / blok tekrarı) Python ile göster. |
| **Gün 34** | Asimetrik Kriptografi (RSA, ECC, Diffie-Hellman) ve Dijital İmzalar | CryptoHack (Introduction & General) | OpenSSL ile RSA anahtar çifti üret, dosya imzala ve doğrula. |
| **Gün 35** | Hash Fonksiyonları (SHA-256, Argon2, bcrypt), Salt, Pepper, HMAC | CryptoHack + OWASP Password Storage Cheat Sheet | Python ile güvenli parola saklama (`argon2-cffi` veya `bcrypt`) ve zayıf MD5 karşılaştırması yaz. |
| **Gün 36** | PKI, Sertifika Otoriteleri (CA), CRL, OCSP, Sertifika Sabitleme | Professor Messer (1.4) | Bir HTTPS sitesinin sertifika zincirini (Root → Intermediate → Leaf) `openssl s_client` ile incele. |
| **Gün 37** | **Hafta 5 Tekrar & Domain 1 Sınavı** | Professor Messer Pop Quizzes + Agent `/quiz` | SY0-701 Domain 1 (30 soru) çöz ve yanlışlarını `notes/faz-2/mistakes.md`'ye ekle. |

### Hafta 6 (Gün 38–44): Tehditler, Zafiyetler ve Azaltma Yöntemleri (SY0-701 Domain 2)
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 38** | Tehdit Aktörleri (APT, Insider, Script Kiddie), Motivasyon & Saldırı Yüzeyi | Professor Messer (Domain 2.1–2.2) | MITRE ATT&CK Groups sayfasından 2 gerçek APT grubunu (ör. APT29, Lazarus) incele ve özetle. |
| **Gün 39** | Sosyal Mühendislik (Phishing, Vishing, BEC, Watering Hole, Typosquatting) | Professor Messer (2.2) + PhishTool (Ücretsiz) | Örnek bir phishing e-postasının SMTP başlıklarını (`SPF`, `DKIM`, `DMARC`, `Received`) analiz et. |
| **Gün 40** | Zafiyet Türleri: Bellek, Yarış Durumu (Race Condition), Yanlış Yapılandırma, Tedarik Zinciri | Professor Messer (2.3) + CVE / NVD (nvd.nist.gov) | Son 1 yılda çıkan 3 kritik CVE'yi NVD'den seç, CVSS skorlarını ve kök nedenlerini analiz et. |
| **Gün 41** | Zararlı Yazılım (Malware) Türleri: Ransomware, Trojan, Rootkit, RAT, Fileless | Professor Messer (2.4) | Malware türlerinin sisteme bulaşma ve kalıcılık (persistence) mekanizmalarını karşılaştırma tablosu yap. |
| **Gün 42** | Ağ Saldırıları: MITM, ARP/DNS Poisoning, DDoS, VLAN Hopping, Replay | Professor Messer (2.4) | Wireshark ile sahte bir ARP spoofing veya SYN flood PCAP örneğini inceleyip anomaliyi tespit et. |
| **Gün 43** | Zafiyet Azaltma (Mitigation): Segmentasyon, Least Privilege, Hardening, Patching | Professor Messer (2.5) | CIS Benchmarks'tan (ücretsiz PDF) Linux veya Nginx için 10 sıkılaştırma (hardening) kuralı çıkar. |
| **Gün 44** | **Hafta 6 Tekrar & Tehdit Modelleme (STRIDE)** | OWASP Threat Modeling + Microsoft Threat Modeling Tool (Ücretsiz) | Kendi bildiğin bir e-ticaret/API uygulamasının mimarisini çiz ve **STRIDE** yöntemiyle tehdit modeli çıkar. |

### Hafta 7 (Gün 45–51): Güvenlik Mimarisi (SY0-701 Domain 3)
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 45** | Bulut Mimarisi (IaaS/PaaS/SaaS), Paylaşımlı Sorumluluk, Serverless, Konteyner | Professor Messer (Domain 3.1) | AWS/Azure/GCP Paylaşımlı Sorumluluk Modelini tablo halinde özetle. |
| **Gün 46** | Kurumsal Altyapı Güvenliği: VPN (IPsec vs WireGuard), NAC, Jump Server, Bastion | Professor Messer (3.2) | Jump server (Bastion host) neden doğrudan SSH'tan güvenlidir? Mimari ve SSH Agent Forwarding riskini not al. |
| **Gün 47** | Veri Koruma: Sınıflandırma, DLP, Maskeleme, Tokenizasyon, At-Rest / In-Transit | Professor Messer (3.3) | Bir veritabanı şemasında PII (kişisel veri) alanlarını belirle ve şifreleme/maskeleme stratejisi tasarla. |
| **Gün 48** | Dayanıklılık ve Kurtarma: RAID, Yedekleme (3-2-1), RPO/RTO, DRP, Yüksek Erişilebilirlik | Professor Messer (3.4) | Ransomware saldırısına karşı immutable (değiştirilemez) yedekleme mimarisi tasarla. |
| **Gün 49** | Güvenli Yazılım Geliştirme Yaşam Döngüsü (SSDLC) & OWASP SAMM | OWASP SAMM (Ücretsiz) | Bir yazılım ekibinin sprint sürecine (planlama → kod → CI/CD → prod) güvenlik kapılarını yerleştir. |
| **Gün 50** | **Domain 3 Uygulama & Mimari İnceleme** | Agent ile mimari değerlendirme | Agent'tan hatalı tasarlanmış bir kurumsal mimari senaryosu iste ve 10 güvenlik açığını tespit et. |
| **Gün 51** | **Hafta 7 Tekrar & Domain 2–3 Karma Sınav** | Agent `/quiz` | 40 soruluk Domain 2 + Domain 3 senaryo testi. |

### Hafta 8 (Gün 52–60): Güvenlik Operasyonları & Yönetişim/Risk (SY0-701 Domain 4 & 5)
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 52** | Varlık Yönetimi, Zafiyet Tarama, Sızma Testi Türleri (Black/Grey/White Box) | Professor Messer (Domain 4.1–4.3) | OpenVAS/Trivy veya Nmap NSE ile kendi yerel Docker konteynerini tara ve çıktıyı yorumla. |
| **Gün 53** | Güvenlik İzleme: SIEM, SOAR, EDR/XDR, NetFlow, Alert Triage | Professor Messer (4.4–4.5) | False Positive, False Negative, True Positive, True Negative kavramlarını 4 gerçek SOC senaryosuyla yaz. |
| **Gün 54** | Kimlik ve Erişim Yönetimi (IAM): RBAC, ABAC, PAM, MFA, SSO, Federation | Professor Messer (4.6) | MFA yorgunluğu (MFA Fatigue) ve SIM Swapping saldırılarına karşı FIDO2/WebAuthn neden üstündür? |
| **Gün 55** | Olay Müdahale Süreci (NIST SP 800-61): Preparation → Lessons Learned | Professor Messer (4.8) + NIST SP 800-61 | Bir veri sızıntısı (Data Breach) senaryosu için 6 aşamalı Olay Müdahale Playbook'u yaz. |
| **Gün 56** | Dijital Adli Bilişim (DFIR) Temelleri: Delil Zinciri, Order of Volatility, Legal Hold | Professor Messer (4.8) | Uçuculuk sırasına (Order of Volatility) göre bir sunucudan delil toplama sırasını dokümante et. |
| **Gün 57** | Yönetişim, Risk ve Uyumluluk (GRC): ISO 27001, NIST CSF, GDPR, KVKK, PCI-DSS | Professor Messer (Domain 5.1–5.2) | Türkiye'de KVKK ve globalde GDPR kapsamında bir güvenlik açığının bildirim yükümlülüklerini özetle. |
| **Gün 58** | Risk Yönetimi: SLE, ALE, ARO, Risk Matrisi, Üçüncü Taraf (Vendor) Riski | Professor Messer (5.2–5.4) | Örnek bir e-ticaret şirketi için 5 risk senaryosunun nicel (ALE) ve nitel analizini yap. |
| **Gün 59** | **CompTIA Security+ (SY0-701) Tam Deneme Sınavı (90 Soru, 90 Dakika)** | Professor Messer + ExamCompass (Ücretsiz) + Agent | 90 soruluk zamanlı deneme sınavı çöz (hedef: ≥ %82). |
| **Gün 60** | **Faz 2 Kapanış & Eksik Giderme** | `PROGRESS.md` | Yanlış yapılan SY0-701 başlıklarını kapat ve Faz 2 özetini Git'e yükle. |

---

## FAZ 3 (Gün 61–95): Web Uygulama Güvenliği & AppSec (PortSwigger BSCP + OWASP Seviyesi)
**Hedef:** Yazılım mühendisliği geçmişini en güçlü silaha dönüştürmek. PortSwigger Web Security Academy (%100 ücretsiz) + OWASP Juice Shop ile hem profesyonel web pentest hem de güvenli kodlama (AppSec) ustalığı kazanmak.

### Hafta 9 (Gün 61–67): Burp Suite, SQL Injection & Kimlik Doğrulama Zafiyetleri
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 61** | Burp Suite Community Kurulumu & Web Keşif Metodolojisi | PortSwigger Academy + Burp Suite Community | Proxy, Repeater, Decoder, Comparer yapılandır; FoxyProxy ile tarayıcı trafiğini yakala. |
| **Gün 62** | SQL Injection (SQLi) — Temel, Login Bypass, UNION-Based | PortSwigger Academy: SQL Injection (Apprentice Lablar) | İlk 5 SQLi labını çöz; her biri için **parametreli sorgu (Prepared Statement)** ile kod düzeltmesini yaz. |
| **Gün 63** | Blind SQL Injection (Boolean-Based, Error-Based, Time-Based) | PortSwigger Academy: Blind SQLi (Practitioner Lablar) | En az 3 Blind SQLi labı çöz; Time-based Blind SQLi'yi otomatikleştiren kendi Python scriptini yaz! |
| **Gün 64** | Authentication (Kimlik Doğrulama) Zafiyetleri: Brute Force, 2FA Bypass, Reset Flaws | PortSwigger Academy: Authentication | 5 Authentication labı çöz; güvenli parola sıfırlama ve rate-limiting mimarisini dokümante et. |
| **Gün 65** | Broken Access Control (IDOR, Yatay/Dikey Yetki Yükseltme) | PortSwigger Academy: Access Control | 6 Access Control labı çöz; backend kodunda (Controller/Middleware) yetkilendirme nasıl yapılmalı? |
| **Gün 66** | Path Traversal (Directory Traversal) & Dosya Yükleme (File Upload) Zafiyetleri | PortSwigger Academy: Path Traversal & File Upload | Toplam 6 lab çöz (Web shell yükleme dahil); güvenli dosya yükleme kontrol listesi çıkar. |
| **Gün 67** | **Hafta 9 Uygulama: OWASP Juice Shop (Bölüm 1 — Docker)** | `docker run -p 3000:3000 bkimminich/juice-shop` | Juice Shop'ta SQLi, IDOR ve Auth kategorilerinden 8 challenge çöz ve kaynak kodda yerlerini bul. |

### Hafta 10 (Gün 68–74): İstemci Tarafı Saldırıları — XSS, CSRF, CORS, Clickjacking
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 68** | Cross-Site Scripting (XSS): Reflected & Stored XSS | PortSwigger Academy: XSS (Apprentice Lablar) | 6 XSS labı çöz; Context-aware Output Encoding ve Content-Security-Policy (CSP) kurallarını yaz. |
| **Gün 69** | DOM-Based XSS & Modern SPA (React/Angular) Güvenliği | PortSwigger Academy: DOM XSS | 4 DOM XSS labı çöz; `innerHTML` / `dangerouslySetInnerHTML` kaynak-hedef (source-sink) analizi yap. |
| **Gün 70** | Cross-Site Request Forgery (CSRF) & SameSite Cookie Korumaları | PortSwigger Academy: CSRF | 5 CSRF labı çöz; Anti-CSRF Token ve `SameSite=Lax/Strict` mekanizmasını karşılaştır. |
| **Gün 71** | CORS Yanlış Yapılandırmaları & Clickjacking | PortSwigger Academy: CORS & Clickjacking | 4 lab çöz; `Access-Control-Allow-Origin: *` vs yansıtılan Origin + `Credentials: true` farkını yaz. |
| **Gün 72** | WebSockets Güvenliği & DOM Clobbering | PortSwigger Academy: WebSockets | 3 WebSockets labı çöz (CSWSH dahil). |
| **Gün 73** | **Hafta 10 Uygulama: OWASP Juice Shop (Bölüm 2 — İstemci Tarafı)** | OWASP Juice Shop (Docker) | Juice Shop'ta XSS, CSRF ve DOM tabanlı 6 challenge çöz ve write-up yaz. |
| **Gün 74** | **Hafta 10 Tekrar & Güvenli Kod İnceleme (Code Review)** | Agent (`/kod-incele`) | Kendi yazdığın veya açık kaynak küçük bir Express/Flask/Spring API'sinde XSS/SQLi/IDOR avı yap. |

### Hafta 11 (Gün 75–81): Sunucu Tarafı İleri Saldırılar — SSRF, Command Injection, XXE, SSTI
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 75** | OS Command Injection (Blind dahil) | PortSwigger Academy: OS Command Injection | Tüm Apprentice + Practitioner Command Injection lablarını çöz; güvenli subprocess çağrısını yaz. |
| **Gün 76** | Server-Side Request Forgery (SSRF) & Bulut Metadata İstismarı | PortSwigger Academy: SSRF | 5 SSRF labı çöz (filtre atlatma dahil); SSRF'yi engellemek için allowlist + DNS rebinding savunması yaz. |
| **Gün 77** | XML External Entity (XXE) Injection | PortSwigger Academy: XXE | 5 XXE labı çöz; XML parser'da DTD kapatma örneklerini (Java/Python/C#) not al. |
| **Gün 78** | Server-Side Template Injection (SSTI) | PortSwigger Academy: SSTI | 4 SSTI labı çöz (Jinja2/ERB/Twig mantığını anla). |
| **Gün 79** | Business Logic (İş Mantığı) Zafiyetleri & Race Conditions | PortSwigger Academy: Business Logic & Race Conditions | 5 Business Logic + 2 Race Condition (Limit Overrun) labı çöz. |
| **Gün 80** | Information Disclosure & Host Header Attacks | PortSwigger Academy: Information Disclosure & Host Header | 5 lab çöz (şifre sıfırlama zehirlemesi dahil). |
| **Gün 81** | **Hafta 11 Tekrar & BSCP Pratik Senaryosu** | PortSwigger Academy | Rastgele seçilen 2 Practitioner seviyesi labı ipucu almadan çözmeye çalış ve tam write-up yaz. |

### Hafta 12 (Gün 82–88): Modern Web & API Güvenliği — JWT, OAuth, GraphQL, Deserialization
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 82** | JWT Saldırıları (None Alg, Weak Secret, `kid` Injection, `jku`) | PortSwigger Academy: JWT Attacks | 5 JWT labı çöz; `hashcat` ile zayıf HS256 secret kırma pratiği yap. |
| **Gün 83** | OAuth 2.0 Güvenlik Zafiyetleri (`redirect_uri`, `state` eksikliği) | PortSwigger Academy: OAuth | 4 OAuth labı çöz; PKCE mekanizmasının neden kritik olduğunu yaz. |
| **Gün 84** | Insecure Deserialization (Güvensiz Serileştirme) | PortSwigger Academy: Insecure Deserialization | 4 Deserialization labı çöz (PHP/Java/Python `pickle` risklerini anla). |
| **Gün 85** | NoSQL Injection & Prototype Pollution | PortSwigger Academy: NoSQLi & Prototype Pollution | 4 lab çöz (MongoDB operatör enjeksiyonu + JS `__proto__` analizi). |
| **Gün 86** | API Güvenliği (OWASP API Top 10: BOLA, BOPLA, Mass Assignment, SSRF) | OWASP API Top 10 + OWASP crAPI (Docker, Ücretsiz) | crAPI'yi Docker ile ayağa kaldır, ilk 4 API zafiyetini (BOLA, Excessive Data Exposure) bul. |
| **Gün 87** | GraphQL API Güvenliği (Introspection, Batching, Yetki Atlatma) | PortSwigger Academy: GraphQL API Vulnerabilities | Tüm GraphQL lablarını çöz. |
| **Gün 88** | HTTP Request Smuggling & Web Cache Poisoning (Kavramsal + Giriş) | PortSwigger Academy: Request Smuggling & Cache Poisoning | 3 giriş seviyesi lab çöz; reverse proxy + backend desync mantığını şematize et. |

### Hafta 13 (Gün 89–95): Web Keşif Otomasyonu, AppSec Yamalama & Faz 3 Sınavı
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 89** | Web Keşif & Fuzzing: `ffuf`, `gobuster`, `feroxbuster`, `SecLists` | SecLists (GitHub) + `ffuf` | Yerel Juice Shop üzerinde dizin, parametre ve vhost fuzzing yap; `cheatsheets/web-fuzzing.md` yaz. |
| **Gün 90** | Otomatik Tarama & Şablon Yazma: `Nuclei` & `OWASP ZAP` | ProjectDiscovery Nuclei + OWASP ZAP | Kendi özel Nuclei YAML şablonunu (ör. açık `.env` veya güvenlik başlığı kontrolü) yaz ve lokalde test et. |
| **Gün 91** | **AppSec Uygulaması: Zafiyetli Kodu Yamala (Patching Day)** | OWASP Juice Shop veya kendi mini vulnerable API'n | 5 farklı zafiyeti (SQLi, XSS, IDOR, SSRF, JWT) içeren küçük bir API'yi hem sömür hem de güvenli koda dönüştür (PR diff gibi belgele). |
| **Gün 92** | **Kara Kutu Web Pentest Simülasyonu — Gün 1** | PortSwigger Mystery Lab (Ücretsiz) / Juice Shop | Hangi zafiyet olduğunu bilmeden 3 adet PortSwigger Mystery Lab çöz. |
| **Gün 93** | **Kara Kutu Web Pentest Simülasyonu — Gün 2** | PortSwigger Mystery Lab / TryHackMe (Ücretsiz Web Odaları) | 3 Mystery Lab daha çöz + profesyonel web pentest raporu (Executive Summary + CVSS + Remediation) yaz. |
| **Gün 94** | **Faz 3 Kapsamlı AppSec & Web Sınavı** | Agent (`/quiz faz-3` + `/writeup-incele`) | 40 soruluk web güvenlik senaryosu + yazdığın pentest raporunun kıdemli pentester gözüyle denetimi. |
| **Gün 95** | **Faz 3 Kapanış & Portföy Güncellemesi** | GitHub / Workspace | En iyi 3 web write-up'ını ve güvenli kod yama çalışmanı düzenle, Git'e kaydet. |

---

## FAZ 4 (Gün 96–130): Ofansif Güvenlik, Ağ Pentest & Active Directory (eJPT / PNPT / CPTS / OSCP Temelleri)
**Hedef:** Sistematik sızma testi metodolojisi (PTES), servis keşfi, Linux/Windows yetki yükseltme, tünelleme (pivoting) ve Active Directory saldırı zincirini uygulamalı öğrenmek.

### Hafta 14 (Gün 96–102): Pentest Metodolojisi, OSINT & Servis Keşfi (Enumeration)
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 96** | Pentest Metodolojisi (PTES) & Pasif Keşif (OSINT) | TCM Security PEH (Ücretsiz YouTube) + `whois`, `crt.sh`, `subfinder` | Kendi belirlediğin bir yasal bug bounty kapsamı (ör. HackerOne/Bugcrowd public scope) üzerinde SADECE pasif OSINT notu çıkar. |
| **Gün 97** | Nmap Ustalığı: TCP/UDP Tarama, NSE Scriptleri, Firewall Atlatma | Nmap Resmi Rehberi + Hack The Box Starting Point (Tier 0) | HTB Starting Point Tier 0'dan 3 makine çöz (Meow, Fawn, Dancing); Nmap tarama strateji rehberini yaz. |
| **Gün 98** | SMB, FTP, Telnet, SNMP, NFS Enumeration | HTB Starting Point (Tier 0–1) + `smbclient`, `enum4linux-ng` | HTB Starting Point Tier 0'ı bitir + Tier 1'den 2 makine çöz; her servis için enumeration checklist çıkar. |
| **Gün 99** | Zafiyet Araştırma, `searchsploit`, Exploit-DB ve PoC Okuma | Exploit-DB + `searchsploit` | Bir Python/C public exploit kodunu çalıştırmadan önce satır satır okuyup (güvenlik kontrolü) yerel hedefte uyarla. |
| **Gün 100** | Metasploit Framework: `msfconsole`, Modüller, Meterpreter, `msfvenom` | Metasploit Unleashed (OffSec, %100 Ücretsiz) | Metasploit Unleashed temellerini uygula; yerel labda (Metasploitable2/3 veya TryHackMe ücretsiz Blue/Ice) dene. |
| **Gün 101** | Reverse Shell, Bind Shell, Shell Stabilizasyonu (TTY Upgrade) | RevShells.com + PayloadsAllTheThings (GitHub) | Bash, Python, Netcat, PowerShell reverse shell'lerini yerel VM'ler arasında test et ve tam interaktif TTY'ye yükselt. |
| **Gün 102** | **Hafta 14 Uygulama: HTB Starting Point Tier 1 Tamamlama** | Hack The Box Starting Point (Ücretsiz) | Kalan Tier 1 makinelerini çöz ve tam PTES formatında 2 write-up yaz. |

### Hafta 15 (Gün 103–109): Parola Saldırıları, Linux & Windows Privilege Escalation
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 103** | Parola Kırma: `John the Ripper`, `Hashcat`, `Hydra`, Wordlist & Rules | Hashcat Wiki + RockYou + `hashid` | Farklı hash türlerini (MD5, SHA256, NTLM, SSH key, ZIP) yerel labda kır; kural tabanlı (rule-based) saldırı dene. |
| **Gün 104** | Linux Privilege Escalation — Bölüm 1: `sudo`, SUID, Capabilities, Cron | GTFOBins + HackTricks + TryHackMe (Ücretsiz Linux PrivEsc) | GTFOBins mantığını öğren; yerel Linux VM'de yanlış yapılandırılmış SUID ve sudo senaryolarını sömür. |
| **Gün 105** | Linux Privilege Escalation — Bölüm 2: PATH Hijacking, Kernel, NFS, `LinPEAS` | LinPEAS (PEASS-ng) + pwn.college | LinPEAS çıktısını "gürültüden sinyali ayırarak" okumayı pratik et; `cheatsheets/linux-privesc.md` oluştur. |
| **Gün 106** | Windows Privilege Escalation — Bölüm 1: Servisler, Unquoted Path, Registry | HackTricks + WinPEAS | Windows yerel servis izinleri (icacls/accesschk) ve AlwaysInstallElevated mantığını incele. |
| **Gün 107** | Windows Privilege Escalation — Bölüm 2: Token Impersonation (SeImpersonate / Potato), UAC | HackTricks + TryHackMe (Ücretsiz Windows Odaları) | `whoami /priv` çıktısındaki kritik yetkilerin (SeImpersonate, SeBackup, SeDebug) sömürülme ve engellenme yollarını yaz. |
| **Gün 108** | Dosya Transfer Teknikleri (Linux ↔ Windows, AV-dostu yöntemler) | `python3 -m http.server`, `certutil`, `scp`, SMB server | Kali ↔ Windows/Linux arası 5 farklı dosya transfer yöntemini test edip cheatsheet'e ekle. |
| **Gün 109** | **Hafta 15 Uygulama: HTB Starting Point Tier 2 (İlk Yarı)** | Hack The Box Starting Point (Ücretsiz) | Tier 2'den 3 makine çöz ve her birinin Privilege Escalation aşamasını detaylı raporla. |

### Hafta 16 (Gün 110–116): Pivoting, Tünelleme & Active Directory Saldırıları (PNPT / CPTS Çekirdeği)
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 110** | Ağ Tünelleme ve Pivoting: SSH Port Forwarding (`-L`, `-R`, `-D`), ProxyChains | SSH Docs + ProxyChains | Docker'da 3 makineli zincir (Saldırgan → Bastion → İç Sunucu) kur, SSH Dynamic Port Forwarding ile iç ağa eriş. |
| **Gün 111** | Modern Pivoting: `Chisel` ve `Ligolo-ng` | Ligolo-ng (GitHub, Ücretsiz) | Aynı 3 makineli Docker labında `Ligolo-ng` ile tünel kurup iç ağa doğrudan Nmap taraması yap. |
| **Gün 112** | Active Directory Lab Kurulumu & Keşif: `BloodHound CE`, `SharpHound`, `NetExec` | GOAD Lite (Orange Cyberdefense, Ücretsiz) veya Microsoft Eval ISO + TCM YouTube | Yerel AD labını kur (RAM kısıtlıysa TryHackMe/HTB ücretsiz AD odaları + teorik/PCAP simülasyon). BloodHound grafiği oku. |
| **Gün 113** | AD İlk Erişim: LLMNR/NBT-NS Poisoning (`Responder`), SMB Relay, Password Spraying | Responder + Impacket + NetExec | LLMNR/SMB Relay saldırı zincirini ve **SMB Signing** ile nasıl önlendiğini uygula/dokümante et. |
| **Gün 114** | Kerberos Saldırıları: AS-REP Roasting & Kerberoasting | Impacket (`GetNPUsers.py`, `GetUserSPNs.py`) | Servis hesabı TGS bileti alma, kırma ve güçlü parola/gMSA ile savunma yöntemlerini uygula. |
| **Gün 115** | Lateral Movement & Credential Dumping: Pass-the-Hash, Pass-the-Ticket, SecretsDump | Impacket (`psexec`, `wmiexec`, `secretsdump`) + Evil-WinRM | NTLM hash ile yatay hareket mantığını ve Credential Guard / Protected Users grubunun savunmasını not al. |
| **Gün 116** | AD Persistence (Kalıcılık): Golden Ticket, Silver Ticket, DCSync | MITRE ATT&CK (`T1558`, `T1003.006`) | DCSync yetkilerinin (`Replicating Directory Changes All`) nasıl tespit edilip kısıtlanacağını yaz. |

### Hafta 17 (Gün 117–123): Binary Güvenliği Giriş & Gerçekçi Kara Kutu Makine Çözümleri
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 117** | Tersine Mühendislik (Reverse Engineering) Giriş: `Ghidra` & `strings` / `ltrace` | Ghidra (NSA, %100 Ücretsiz) + crackmes.one | Basit bir C binary'sini Ghidra'da decompile edip gömülü parola kontrol mantığını çöz. |
| **Gün 118** | Bellek Zafiyetleri Giriş: Stack Buffer Overflow Kavramı & Korumalar (NX, ASLR, Canary) | pwn.college (Program Security — Ücretsiz) | Kontrollü bir C programında `gets()` kaynaklı taşmayı GDB'de gözlemle; derleyici korumalarını (`checksec`) incele. |
| **Gün 119** | **Kara Kutu Makine #1 (Easy — Linux)** | Hack The Box (Ücretsiz Aktif Makine) veya TryHackMe (Ücretsiz) | İpucu almadan makineyi çöz (User + Root flag) ve tam write-up yaz. |
| **Gün 120** | **Kara Kutu Makine #2 (Easy — Web + PrivEsc)** | Hack The Box / TryHackMe / VulnHub (Ücretsiz VM) | Makineyi çöz; keşiften root'a kadar zaman çizelgesi çıkar. |
| **Gün 121** | **Kara Kutu Makine #3 (Easy-Medium — Windows)** | Hack The Box / TryHackMe (Ücretsiz) | Windows tabanlı makineyi çöz ve Windows PrivEsc notlarını güncelle. |
| **Gün 122** | **Kara Kutu Makine #4 (Medium — Çoklu Adım)** | Hack The Box / VulnHub (Ücretsiz) | Daha az ipucu, daha derin enumeration ile makineyi çöz. |
| **Gün 123** | **Kara Kutu Makine #5 (Zamanlı Mini Sınav — 4 Saat)** | HTB Starting Point Tier 2 / VulnHub | 4 saatlik süre tutarak tek başına bir makineyi çöz. |

### Hafta 18 (Gün 124–130): Pentest Otomasyonu, Raporlama & Faz 4 Değerlendirmesi
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 124** | Kendi Pentest Keşif Scriptini Yazma (Recon Automator) | Python / Bash | Nmap + HTTP başlık + dizin taramasını tek komutta orkestre edip Markdown raporu üreten `scripts/auto_recon.py` yaz. |
| **Gün 125** | Profesyonel Sızma Testi Raporu Yazma (TCM / OSCP Standardı) | TCM Security Sample Pentest Report (GitHub, Ücretsiz) | Çözdüğün makinelerden birini gerçek bir müşteri raporuna (Yönetici Özeti, Risk Matrisi, Teknik Bulgular, Kanıtlar, Çözüm) dönüştür. |
| **Gün 126** | Kırmızı Takım → Mavi Takım Köprüsü: Kendi Saldırının İzlerini Görmek | Yerel Linux/Windows VM + Loglar | Kendi yaptığın bir Nmap taraması + SSH brute force + reverse shell'in sistem loglarında bıraktığı izleri incele. |
| **Gün 127** | **Kara Kutu Makine #6 (Tekrar & Hız Pratiği)** | Hack The Box / TryHackMe | 3 saat içinde tam çözüm + write-up. |
| **Gün 128** | **Faz 4 Teknik Rapor Denetimi** | Agent (`/writeup-incele`) | Yazdığın profesyonel pentest raporunu Agent ile denetle ve eksiklerini düzelt. |
| **Gün 129** | **Faz 4 Kapsamlı Ofansif Güvenlik Sınavı** | Agent (`/quiz faz-4`) | 40 soruluk Enumeration, PrivEsc, Pivoting ve Active Directory senaryo sınavı. |
| **Gün 130** | **Faz 4 Kapanış & Ara Değerlendirme** | `PROGRESS.md` | Red Team mi, AppSec mi, Blue Team mi daha çok ilgini çekti? İlk kariyer gözlemini kaydet. |

---

## FAZ 5 (Gün 131–160): Defansif Güvenlik, SOC, SIEM & Olay Müdahale (BTL1 / HTB CDSA Seviyesi)
**Hedef:** Saldırıları tespit etme (Detection Engineering), SIEM yönetme, zararlı ağ trafiğini ve belleği analiz etme, phishing ve olay müdahale (DFIR) süreçlerini uçtan uca yönetme.

### Hafta 19 (Gün 131–137): SOC Temelleri, MITRE ATT&CK, Sysmon & Windows/Linux Log Analizi
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 131** | SOC Yapısı (Tier 1/2/3), Alert Triage ve Olay Yaşam Döngüsü | LetsDefend (Ücretsiz) + TryHackMe (Ücretsiz SOC Odaları) | LetsDefend'de ilk 2 ücretsiz SOC alarmını (Alert Triage) incele ve kapatma raporu yaz. |
| **Gün 132** | MITRE ATT&CK Framework & Cyber Kill Chain / Diamond Model | attack.mitre.org + MITRE ATT&CK Navigator (Ücretsiz) | Gerçek bir ransomware saldırısını (ör. Conti/LockBit) ATT&CK Navigator üzerinde haritalandır. |
| **Gün 133** | Windows Event Logs Derinlemesine (Security, System, PowerShell Operational) | Ultimate Windows Security (Ücretsiz) | Kritik Event ID'ler (`4624`, `4625`, `4688`, `4698`, `4720`, `7045`, `4104`) için `cheatsheets/windows-events.md` yaz. |
| **Gün 134** | Sysmon Kurulumu ve SwiftOnSecurity / Olaf Hartong Yapılandırması | Sysinternals Sysmon (Ücretsiz) + GitHub | Kendi test VM'ine Sysmon kur; Process Creation (`ID 1`), Network Connection (`ID 3`), Registry (`ID 13`) loglarını incele. |
| **Gün 135** | Linux Log Analizi ve `auditd` (Olay İzleme) | Linux `auditd` + `/var/log/auth.log` | Linux VM'de `/etc/passwd` ve `sudoers` değişikliklerini izleyen `auditd` kuralları yaz ve tetikle. |
| **Gün 136** | Tehdit İstihbaratı (CTI): IoC, TTP, Pyramid of Pain, VirusTotal, AbuseIPDB | VirusTotal, AbuseIPDB, AlienVault OTX, URLhaus (Ücretsiz) | Şüpheli 3 hash/IP/domain'i açık kaynak CTI araçlarıyla zenginleştirip (enrichment) raporla. |
| **Gün 137** | **Hafta 19 Uygulama: Phishing Analizi (BTL1 Standardı)** | Blue Team Labs Online (Ücretsiz Phishing Lab) + CyberChef | Gerçekçi bir phishing e-postasının başlıklarını, eklerini ve URL yönlendirmelerini güvenli ortamda analiz et. |

### Hafta 20 (Gün 138–144): SIEM (Wazuh), Detection Engineering (Sigma & YARA)
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 138** | Yerel SIEM Kurulumu: **Wazuh** (Docker Single-Node, %100 Ücretsiz) | Wazuh Resmi Dokümantasyonu (Docker) | Wazuh'yu Docker ile kur, kendi Linux/Windows lab VM'ine Wazuh Agent bağla ve log akışını doğrula. |
| **Gün 139** | SIEM Sorgulama, Korelasyon ve Dashboard Oluşturma | Wazuh Dashboard (OpenSearch) | Wazuh'da brute-force, yeni kullanıcı oluşturma ve şüpheli PowerShell komutlarını yakalayan sorgular yaz. |
| **Gün 140** | **Purple Team Günü:** Saldır & Wazuh'da Yakala! | Kali VM + Wazuh | Kali'den lab makinesine Nmap, Hydra ve basit bir SQLi saldırısı yap; Wazuh'da oluşan alarmları incele. |
| **Gün 141** | Detection Engineering: **Sigma Kuralları** Yazma | SigmaHQ (GitHub, Ücretsiz) + Uncoder.io (Ücretsiz) | Encoded PowerShell (`-enc`) ve `whoami`/`net user` keşif zincirini yakalayan 2 özel Sigma kuralı yaz. |
| **Gün 142** | **YARA Kuralları** ile Zararlı Dosya ve Bellek Tespiti | YARA Resmi Docs + Awesome YARA | EICAR test dosyası ve basit bir PHP web shell'i tespit eden 3 YARA kuralı yaz ve `yara` CLI ile test et. |
| **Gün 143** | IDS/NSM: **Suricata** veya **Zeek** ile Ağ Tabanlı Tespit | Zeek / Suricata (Ücretsiz) | Örnek bir zararlı PCAP dosyasını Zeek veya Suricata'dan geçirip `conn.log`, `dns.log`, `http.log` analiz et. |
| **Gün 144** | **Hafta 20 Uygulama: CyberDefenders Ücretsiz SIEM / Log Vakası** | CyberDefenders (Ücretsiz Lablar) | 1 adet ücretsiz SIEM/Log analizi vakasını çöz ve SOC inceleme raporu (write-up) yaz. |

### Hafta 21 (Gün 145–151): Ağ Adli Bilişimi (PCAP) & Bellek/Disk Adli Bilişimi (DFIR)
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 145** | Wireshark ile Zararlı Trafik Analizi — Bölüm 1 (HTTP/DNS/SMB) | Malware-Traffic-Analysis.net (%100 Ücretsiz) | 1 gerçek zararlı trafik egzersizini indir (sadece PCAP analizi, zararlıyı çalıştırma!); bulaşan IP, MAC ve C2 adresini bul. |
| **Gün 146** | Wireshark ile Zararlı Trafik Analizi — Bölüm 2 (C2, Beaconing, Exfiltration) | Malware-Traffic-Analysis.net + `tshark` | İkinci bir PCAP vakasında veri sızdırma (exfiltration) ve DNS/HTTP beaconing örüntüsünü tespit et. |
| **Gün 147** | Bellek Adli Bilişimi (Memory Forensics): **Volatility 3** Temelleri | Volatility 3 (Ücretsiz) + CyberDefenders / BTLO Ücretsiz Memory Lab | Bir RAM imajında çalışan süreçleri (`pslist`, `pstree`), ağ bağlantılarını (`netscan`) ve gizli süreçleri bul. |
| **Gün 148** | Volatility 3 İleri: DLL Enjeksiyonu, `malfind`, Komut Satırı ve Hash Çıkarma | Volatility 3 + BTLO / CyberDefenders | Bellek imajından şüpheli süreç dump et ve YARA kuralı ile tara. |
| **Gün 149** | Windows Disk & Artifact Analizi (Prefetch, Shimcache, Amcache, Registry, LNK) | Eric Zimmerman Tools (Ücretsiz) + Autopsy | Windows üzerinde program çalıştırma kanıtlarını (Execution Artifacts) özetleyen `cheatsheets/windows-dfir.md` yaz. |
| **Gün 150** | Statik Zararlı Yazılım Analizi (Güvenli Temeller — Çalıştırmadan!) | `exiftool`, `strings`, `PEStudio`, `Detect It Easy`, `Ghidra` | Zararsız bir test binary'si veya Flare-VM/eğitim örneği üzerinde PE başlığı, import tablosu ve entropi analizi yap. |
| **Gün 151** | **Hafta 21 Uygulama: Blue Team Labs Online (BTLO) Ücretsiz DFIR Vakası** | Blue Team Labs Online (Ücretsiz) | 1 adet ücretsiz DFIR/Incident Response vakasını baştan sona çöz ve zaman çizelgesi (timeline) çıkar. |

### Hafta 22 (Gün 152–160): Threat Hunting, Olay Müdahale Simülasyonu & Faz 5 Sınavı
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 152** | Tehdit Avcılığı (Threat Hunting) Metodolojisi: Hipotez Odaklı Av | TaHiTI Framework + MITRE ATT&CK | "Saldırgan zamanlanmış görev (Scheduled Task) ile kalıcılık sağladı" hipotezi için veri kaynağı ve sorgu planı yaz. |
| **Gün 153** | Uç Nokta Toplama & Canlı Müdahale: **Velociraptor** veya **KAPE** Mantığı | Velociraptor (Açık Kaynak, Ücretsiz) | Velociraptor'ı yerel labda dene veya VQL (Velociraptor Query Language) ile temel artifact toplama sorgusu yaz. |
| **Gün 154** | SOAR & Defansif Otomasyon (Yazılım Mühendisi Süper Gücü!) | Python + VirusTotal / AbuseIPDB Free API | Şüpheli IP/hash listesini okuyup API'den itibar puanı çeken ve riskli olanları Markdown tablosuna yazan `scripts/ioc_enricher.py` yaz. |
| **Gün 155** | **Tam Olay Müdahale (IR) Masa Başı Tatbikatı (Tabletop)** | Agent + NIST SP 800-61 | Agent sana aşamalı bir Ransomware / Veri Sızıntısı senaryosu yönetsin; Containment, Eradication ve Recovery kararlarını ver. |
| **Gün 156** | **Blue Team Vaka Çözümü #1 (Zamanlı — LetsDefend / CyberDefenders)** | LetsDefend / CyberDefenders (Ücretsiz) | 2 saat içinde 1 komple vaka çöz + profesyonel Olay Müdahale Raporu yaz. |
| **Gün 157** | **Blue Team Vaka Çözümü #2 (PCAP + Log Korelasyonu)** | Malware-Traffic-Analysis.net / BTLO | PCAP + log verisini birleştirerek saldırının tam Kill Chain özetini çıkar. |
| **Gün 158** | **Detection Engineering İncelemesi** | Agent (`/writeup-incele`) | Yazdığın Sigma, YARA kurallarını ve IR raporunu SOC Lideri gözüyle denetlet. |
| **Gün 159** | **Faz 5 Kapsamlı Defansif Güvenlik (BTL1/CDSA) Sınavı** | Agent (`/quiz faz-5`) | 40 soruluk SIEM, Log, PCAP, DFIR ve Threat Hunting sınavı. |
| **Gün 160** | **Faz 5 Kapanış** | `PROGRESS.md` + Git | Tüm Sigma/YARA kurallarını, `ioc_enricher.py` aracını ve DFIR raporlarını düzenleyip commit at. |

---

## FAZ 6 (Gün 161–180): DevSecOps, Bulut Güvenliği, Capstone Projesi & İşe Hazırlık
**Hedef:** Yazılım mühendisliği diplomanı siber güvenlik yetkinliğiyle birleştirip seni diğer tüm yeni mezunların önüne geçirecek **DevSecOps + CloudSec + Gerçekçi GitHub Portföyü + Mülakat Hazırlığı** oluşturmak.

### Hafta 23 (Gün 161–167): DevSecOps, Konteyner & Bulut Güvenliği
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 161** | DevSecOps & Shift-Left Güvenlik: SAST, DAST, SCA, Secret Scanning | GitHub Actions (Ücretsiz) + `Gitleaks` | Örnek bir repoya GitHub Actions ile `Gitleaks` (secret scanning) entegre et; sahte bir API key commit edip pipeline'ın engellemesini doğrula. |
| **Gün 162** | Statik Kod Analizi (SAST): **Semgrep** ile Özel Güvenlik Kuralı Yazma | Semgrep OSS (Ücretsiz) | Örnek bir backend kodunu Semgrep ile tara ve SQLi/eval kullanımını yakalayan **1 özel YAML kuralı** yaz. |
| **Gün 163** | Yazılım Tedarik Zinciri & SCA: **Trivy** + SBOM (CycloneDX) | Trivy (Aqua Security, Ücretsiz) | Bir Docker imajını ve `package.json`/`requirements.txt` bağımlılıklarını Trivy ile tara, SBOM üret ve kritik CVE'leri kapat. |
| **Gün 164** | Docker Güvenliği & Sıkılaştırma (Rootless, Capabilities, Multi-stage, Read-Only) | KillerCoda (Ücretsiz) + CIS Docker Benchmark | Zafiyetli bir Dockerfile'ı (root user, latest tag, secret in ENV) sertleştirilmiş (hardened) üretim Dockerfile'ına çevir. |
| **Gün 165** | Kubernetes Güvenliği Temelleri (RBAC, Pod Security, NetworkPolicy, Secrets) | KillerCoda (Ücretsiz K8s Security Senaryoları) | KillerCoda'da 3 ücretsiz Kubernetes güvenlik senaryosu tamamla. |
| **Gün 166** | Bulut Güvenliği & IAM (AWS/Azure/GCP): En Az Yetki, S3/Blob Misconfig | **flaws.cloud** (%100 Ücretsiz) | `flaws.cloud` (Level 1–6) tüm seviyelerini çöz; bulut yapılandırma hatalarını ve IaC (`Checkov`) ile nasıl önlendiğini yaz. |
| **Gün 167** | İleri Cloud IAM Pratiği | **Wiz: The Big IAM Challenge** (%100 Ücretsiz) | The Big IAM Challenge'daki IAM politika zafiyetlerini çöz ve güvenli IAM policy yazım prensiplerini özetle. |

### Hafta 24 (Gün 168–174): Final Capstone Projesi — "Purple Team & DevSecOps Portföy Projesi"
> Bu 7 günde mülakatlarda ekran paylaşıp gösterebileceğin **gerçek bir mühendislik projesi** inşa edeceksin.

| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 168** | Capstone Tasarımı & Tehdit Modelleme (STRIDE) | GitHub + Mermaid | Kendi seçtiğin dilde (Python/Node/Go/Java) küçük bir microservice/API uygulaması tasarla ve STRIDE tehdit modelini çıkar. |
| **Gün 169** | Capstone — Kasıtlı Zafiyetli Sürüm (`v1-vulnerable`) | Docker + Git Branch | Uygulamanın `v1-vulnerable` dalında 3 gerçekçi zafiyet (ör. IDOR, SQLi/NoSQLi, SSRF veya JWT hatası) bulundur. |
| **Gün 170** | Capstone — Ofansif Kanıt (Red Team PoC & Pentest Raporu) | Burp Suite Community + Python | Kendi uygulamana profesyonel pentest yap, Python PoC exploit scripti ve CVSS'li pentest raporu yaz. |
| **Gün 171** | Capstone — Güvenli Kod Yaması (`v2-hardened`) & Birim Testleri | Git PR + Semgrep | Zafiyetleri kaynak kodda kapat, güvenlik regresyon testleri ekle ve temiz bir Pull Request gibi belgele. |
| **Gün 172** | Capstone — Otomatik DevSecOps CI/CD Pipeline | GitHub Actions + Semgrep + Trivy + Gitleaks | Her push/PR'da SAST + SCA + Secret Scan + Container Scan çalıştıran yeşil CI/CD pipeline'ı ayağa kaldır. |
| **Gün 173** | Capstone — Defansif Tespit Katmanı (Blue Team) | Wazuh / Sigma / Yapısal JSON Loglama | Uygulamaya güvenlik olaylarını loglayan yapısal loglama ekle ve saldırıları yakalayan Sigma kurallarını repoya koy. |
| **Gün 174** | Capstone — Mimari README & Demo Dokümantasyonu | Markdown + Mermaid | Recruiter ve teknik liderlerin 2 dakikada hayran kalacağı profesyonel GitHub `README.md` hazırla. |

### Hafta 25 (Gün 175–180): Uzmanlık Seçimi, Portföy, CV & Teknik Mülakat Kampı
| Gün | Konu | Ücretsiz Kaynak & Araç | Günlük Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **Gün 175** | Kariyer Yolu Kararı & 90 Günlük İleri Yol Haritası | Kendi verilerin (`PROGRESS.md`) | 4 ana rolden birini birincil hedefin seç: **AppSec Engineer**, **Junior Pentester**, **SOC Analyst**, **DevSecOps / Cloud Security Engineer**. |
| **Gün 176** | GitHub Portföyü & Teknik Blog (Write-up) Yayınlama | GitHub Pages / Medium / Hashnode (Ücretsiz) | Kendi yazdığın araçları (`scripts/`), en iyi 5 lab write-up'ını ve Capstone projeni kamuya açık profesyonel portföye dönüştür. |
| **Gün 177** | ATS Uyumlu Siber Güvenlik CV'si & LinkedIn Optimizasyonu | Agent ile CV incelemesi | Yazılım mühendisliği diplomanı + 180 günlük uygulamalı lablarını + Capstone projeni öne çıkaran 1 sayfalık CV hazırla. |
| **Gün 178** | **Teknik Mülakat Simülasyonu #1 (Genel Güvenlik + Ağ + Web/AppSec)** | Agent (`/mulakat`) | 10 soruluk gerçekçi teknik mülakat + zayıf cevapların revizyonu. |
| **Gün 179** | **Teknik Mülakat Simülasyonu #2 (Senaryo & Olay Müdahale / Canlı Kod İnceleme)** | Agent (`/mulakat`) | Canlı zafiyetli kod inceleme + "Sunucumuzda şüpheli trafik var, ilk 5 adımın ne?" vaka mülakatı. |
| **Gün 180** | **Mezuniyet Değerlendirmesi & Sonraki Adım (İlk Sertifika / İş Başvuruları)** | `PROGRESS.md` | 180 günün tam değerlendirmesi. Bütçe oluştuğunda ilk hangi gerçek sınava (ör. Security+, BSCP, BTL1, PNPT) gireceğinin planı ve aktif iş başvuru stratejisi! |

---

## 3. Başarı Kuralları (Bu Planı Sertifikalı Eğitimden Daha Etkili Kılan Şey)
1. **İzle-Geç Yasaktır:** Her video veya okuma gününde mutlaka terminal açıp uygulama yapacaksın.
2. **Yazmadığın Şeyi Bilmiyorsun:** Çözdüğün her lab ve makine için `writeups/` klasörüne kendi cümlelerinle kısa da olsa rapor yaz.
3. **Kendi Araçlarını Yaz:** Yazılım mühendisisin — hazır araçları kullan ama mantığını anlamak için küçük Python/Bash versiyonlarını kendin kodla.
4. **Süreklilik > Maraton:** Günde 10 saat çalışıp 5 gün ara vermek yerine, her gün düzenli 2.5–3 saat çalış ve `AGENTS.md` içindeki `/gun-basla` → `/gun-bitir` döngüsünü bozma.
