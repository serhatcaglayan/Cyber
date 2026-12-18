# 🛡️ Sıfırdan Sektör Standardına: 180 Günlük Siber Güvenlik Eğitim Deposu

![Focus](https://img.shields.io/badge/Odak-Red%20%7C%20Blue%20%7C%20AppSec%20%7C%20DevSecOps-0f172a?style=flat-square)
![Progress](https://img.shields.io/badge/İlerleme-Gün%200%20%2F%20180-2563eb?style=flat-square)
![Budget](https://img.shields.io/badge/Kaynaklar-%25100%20Ücretsiz%20%26%20Açık%20Kaynak-16a34a?style=flat-square)

Yazılım mühendisliği temelini **Ofansif Güvenlik (Red Team)**, **Defansif Güvenlik (Blue Team / SOC)**, **Uygulama Güvenliği (AppSec)** ve **DevSecOps** yetkinlikleriyle birleştirmek için hazırlanmış **180 günlük, gün gün yapılandırılmış** kişisel siber güvenlik eğitim, laboratuvar ve portföy deposu.

---

## 🎯 Eğitim Hedefi ve Sertifika Standardı

Bu depo, sektördeki geçerliliği yüksek sertifikalı eğitimlerin kapsamını **%100 ücretsiz** platformlar ve açık kaynak araçlarla uygulamalı olarak tamamlamak üzere tasarlanmıştır:

| Faz | Gün | Kapsam | Hedeflenen Sektör Standardı |
| :--- | :---: | :--- | :--- |
| **Faz 1** | 1 – 30 | Linux, Ağ (TCP/IP, Subnetting, Wireshark), Windows/AD & Sistem İç Yapısı | Cisco CCNA (Çekirdek) |
| **Faz 2** | 31 – 60 | Kriptografi, IAM, Mimari Güvenlik, STRIDE, Risk & Olay Müdahale | CompTIA Security+ (SY0-701) |
| **Faz 3** | 61 – 95 | Web & API Güvenliği, Burp Suite, OWASP Top 10, Güvenli Kodlama (AppSec) | PortSwigger BSCP / OWASP |
| **Faz 4** | 96 – 130 | Ağ Pentest, Enumeration, PrivEsc, Pivoting, Active Directory & Raporlama | eJPT / PNPT / HTB CPTS / OSCP |
| **Faz 5** | 131 – 160 | SOC, Yerel SIEM (Wazuh), Sysmon, Sigma & YARA, PCAP & Bellek Adli Bilişimi | BTL1 / HTB CDSA |
| **Faz 6** | 161 – 180 | DevSecOps (CI/CD), Konteyner & Bulut IAM Güvenliği, Purple Team Capstone | AppSec / DevSecOps / CloudSec |

---

## 📂 Depo Yapısı

```text
.
├── CURRICULUM_180_DAYS.md   # Gün 1'den Gün 180'e tam eğitim planı ve ücretsiz kaynaklar
├── PROGRESS.md              # Günlük ilerleme, quiz puanları ve aralıklı tekrar takibi
├── AGENTS.md                # Sokratik mentorluk, etik sınırlar ve günlük çalışma kuralları
├── notes/                   # Fazlara göre ayrılmış kavramsal ders notları
├── writeups/                # Çözülen lab, CTF ve makineler için profesyonel raporlar
├── scripts/                 # Python ve Bash ile geliştirilen özel güvenlik araçları
└── cheatsheets/             # Komut, metodoloji ve analiz özetleri
```

---

## 🛠️ Kullanılan Ücretsiz Platformlar ve Araçlar

- **Eğitim & Lab Platformları:** PortSwigger Web Security Academy, OverTheWire, pwn.college, TryHackMe (Ücretsiz), Hack The Box (Starting Point & Ücretsiz), Cisco Skills for All, Professor Messer, Jeremy's IT Lab, OWASP Juice Shop, LetsDefend (Ücretsiz), Blue Team Labs Online (Ücretsiz), CyberDefenders (Ücretsiz), Malware-Traffic-Analysis.net, KillerCoda, flaws.cloud, Wiz Big IAM Challenge.
- **Açık Kaynak Araçlar:** Kali Linux, Wireshark, Nmap, Burp Suite Community, OWASP ZAP, ffuf, Nuclei, Metasploit Framework, Impacket, BloodHound CE, Ghidra, Wazuh SIEM, Sysmon, Volatility 3, CyberChef, Sigma, YARA, Semgrep, Trivy, Gitleaks, Docker.

---

## ⚖️ Etik ve Yasal Sorumluluk Beyanı (Rules of Engagement)

Bu depoda yer alan tüm notlar, scriptler ve write-up çalışmaları **yalnızca eğitim ve savunma amaçlıdır**. Tüm test ve uygulamalar izole yerel laboratuvar ortamlarında (`localhost`, Docker, sanal makineler) veya açıkça izin verilen yasal eğitim platformlarında gerçekleştirilmektedir.
