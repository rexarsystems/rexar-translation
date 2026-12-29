# Rexar Translation Platform
منصة الترجمة الذكية وفائقة السرعة، قابلة للتثبيت الفوري على خادمك أو جهازك الشخصي، مع مرونة التبديل بين المحركات السحابية والتشغيل المحلي (Offline) ولوحة إدارة متكاملة.
---

> [!IMPORTANT]
> **تحديث أمني مهم: الإصدار 2.3.1 (29 ديسمبر 2026).** إذا كانت المنصة مثبّتة لديك فحدّثها الآن. [الجديد في 2.3.1](https://github.com/rexarsystems/rexar-translation/releases/tag/v2.3.1) · [التحديث الأمني وخطوات ما بعده](https://github.com/rexarsystems/rexar-translation/releases/tag/v2.3.0)
>
> **Important security update: version 2.3.1.** If you already run the platform, please update now. [What is new in 2.3.1](https://github.com/rexarsystems/rexar-translation/releases/tag/v2.3.1) · [Security update and next steps](https://github.com/rexarsystems/rexar-translation/releases/tag/v2.3.0)

## 🔄 التحديث | Update

**سيرفر Linux:**
```bash
cd /opt/tr && sudo docker compose pull && sudo docker compose up -d --force-recreate
```

**الكمبيوتر الشخصي (من مجلد المشروع):**
```
docker compose pull
docker compose up -d --force-recreate
```

---

## 🚀 التثبيت السحابي التلقائي (Ubuntu / Debian VPS)
للتثبيت والتشغيل الفوري بأمر واحد:
```bash
curl -sSL https://tr.rexar.net/cdn/2026/install.sh | sudo bash
```

---

## 💻 التشغيل على الكمبيوتر الشخصي محلياً (Local PC)

### 1. استنساخ المستودع والدخول للمجلد:
```bash
git clone https://github.com/rexarsystems/rexar-translation.git
cd rexar-translation
```

### 2. التشغيل بالحاويات بأمر واحد (Docker Compose):
```bash
docker compose up -d
```
ثم افتح المتصفح مباشرة على: `http://localhost:38983`

---

## 📖 دليل الاستخدام والتوثيق الكامل:
[https://tr.rexar.net/docs](https://tr.rexar.net/docs)

© 2026 Rexar Systems.
