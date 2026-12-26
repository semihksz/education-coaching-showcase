🇹🇷 Türkçe | [🇬🇧 English](README.en.md)

# Eğitim ve Koçluk Platformu

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React-149ECA?style=for-the-badge&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=white) ![LiveKit](https://img.shields.io/badge/LiveKit-1F2937?style=for-the-badge) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) 

## 📌 Genel Bakış

Öğrenci koçluğu ve rehberlik süreçleri için geliştirilen, **web ve mobil istemcileri, görüntülü görüşme altyapısı ve kendi yayın araçları** olan büyük ölçekli bir eğitim platformu.

## 📊 Ölçek

| 2.000+ dosya | 850+ Go dosyası | 900+ TypeScript dosyası | 800+ test dosyası |
| :---: | :---: | :---: | :---: |

## 📈 Geliştirme İstatistikleri

| 340+ pull request | 175+ issue | 230+ aktif dal |
| :---: | :---: | :---: |

## 🧩 Platform Bileşenleri

| Bileşen | Görevi | Teknoloji |
| --- | --- | --- |
| Backend | Ana API ve iş katmanı | Go, chi, PostgreSQL |
| Web | Tarayıcı arayüzü | React 18, TypeScript, Vite |
| Mobil | iOS ve Android istemcisi | React Native |
| Görüşme altyapısı | Gerçek zamanlı görüntülü görüşme ve kayıt | LiveKit, Egress, Redis, WebRTC |
| Yayın paneli | Sürüm derleme ve yayınlama aracı | Go, React |
| Altyapı | Ortam tanımları ve sürekli teslimat | Docker, Helm, GitHub Actions |

## 🛠️ Teknoloji Yığını

| Alan | Araçlar |
| --- | --- |
| Backend | Go, chi, pgx, JWT, TOTP |
| Web | React, React Router, React Hook Form, Zod, Radix UI, TipTap, FullCalendar, Recharts, PDF.js |
| Mobil | React Native, React Navigation, Reanimated, Gesture Handler |
| Gerçek zamanlı | LiveKit, WebRTC, Redis |
| Belge üretimi | Excelize, gofpdf |
| Test ve kalite | Go testing, Vitest, Jest, ESLint, Prettier |
| DevOps | Docker, Kubernetes (Helm), GitHub Actions |

## ⚙️ Mühendislik Yaklaşımı

- GitHub Actions ile sürekli entegrasyon
- Staging ve production için ayrı yayın akışları
- Helm ile tanımlanmış Kubernetes dağıtımı
- Backend ve frontend tarafında kapsamlı otomatik testler

## 🔄 Geliştirme ve Yayın Süreci

```mermaid
flowchart LR
    A[Issue] --> B[Geliştirme] --> C[Pull request] --> D[İnceleme ve test] --> E[Staging] --> F[Production]
```

| Aşama | Yapılan iş |
| --- | --- |
| Planlama | İş tanımlanır ve issue açılır |
| Geliştirme | Değişiklik ayrı bir dalda yapılır |
| Kalite kontrol | Pull request test edilir |
| Staging | Değişiklik canlıya benzer ortamda doğrulanır |
| Production | Onaylanan sürüm yayınlanır |

## 👤 Rolüm: Teknik Ekip Lideri

Projede işin tanımlanmasından canlıya alınmasına kadarki akışı yönettim:

- **İş planlama:** İhtiyaçları issue'lara dönüştürmek
- **Kalite kontrol:** Pull request'leri test etmek
- **Staging yayınları:** Değişiklikleri staging ortamına almak ve doğrulamak
- **Production yayınları:** Onaylanan sürümleri canlıya almak

---

> 🔒 Bu proje özel bir kod tabanıdır. Kaynak kod, iş mantığı ve müşteri bilgileri paylaşılmaz.
