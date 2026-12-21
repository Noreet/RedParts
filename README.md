# RedParts / KedasGroup Storefront

| English | Deutsch | العربية |
|---|---|---|
| [Documentation](#english) | [Dokumentation](#deutsch) | [التوثيق](#العربية) |

---

# English

## Overview

**RedParts** is an Angular 11 storefront for auto parts and vehicle accessories. The project includes two demonstration home-page variants, multiple desktop and mobile header layouts, a shop and product catalog, shopping cart and wishlist flows, account management, blog pages, vehicle selection, currency and language controls, and a fake API layer for local development.

This repository is suitable for frontend demonstrations, UI prototyping, and integration with a real backend. Its data and account services use in-memory fake implementations by default, so the application can be explored without an external database or REST service.

## Features

- Responsive storefront built with Angular and SCSS
- Two home-page layouts
- Multiple spaceship-style and classic desktop header variants
- Two mobile header variants
- Product categories, catalog filters, search, sorting, and vehicle-based finder
- Product details, image gallery, reviews, compare, wishlist, and quick view
- Shopping cart and checkout demo
- PayPal integration component
- Customer account, dashboard, profile, orders, addresses, and password pages
- Blog and article pages
- Internationalization and RTL support
- Server-side rendering and prerendering support with Angular Universal
- Lazy-loaded feature modules and reusable UI components

## Technology stack

| Area | Technology |
|---|---|
| Framework | Angular 11 |
| Language | TypeScript 4.0 |
| Styling | SCSS and Bootstrap 4 |
| State/data utilities | RxJS 6 |
| Routing | Angular Router |
| Internationalization | ngx-translate and MessageFormat |
| UI components | Owl Carousel, PhotoSwipe, ngx-toastr |
| Payments | ngx-paypal |
| SSR | Angular Universal and Express |
| Unit testing | Jasmine and Karma |
| End-to-end testing | Protractor |

## Project structure

```text
.
├── projects/storefront/src/
│   ├── app/
│   │   ├── api/                 # API contracts and fake implementations
│   │   ├── components/          # Root application component
│   │   ├── functions/           # Validators and utility functions
│   │   ├── interfaces/          # Shared TypeScript interfaces
│   │   ├── modules/
│   │   │   ├── account/         # Login and customer account pages
│   │   │   ├── blog/            # Blog routes and components
│   │   │   ├── header/          # Desktop and mobile header modules
│   │   │   ├── home-one/        # Primary home-page variant
│   │   │   ├── home-two/        # Secondary home-page variant
│   │   │   ├── shop/            # Catalog and product pages
│   │   │   ├── site/            # Informational site pages
│   │   │   └── shared/          # Shared components, pipes, and directives
│   │   └── services/            # Cart, wishlist, compare, currency, and other services
│   ├── assets/i18n/             # English, RTL English, and Russian translations
│   └── environments/            # Development and production settings
├── angular.json                 # Angular CLI projects and build targets
├── package.json                 # Dependencies and npm scripts
└── package-lock.json            # Reproducible npm dependency versions
```

## Requirements

- Node.js 12 or 14 for the closest compatibility with Angular 11
- npm 6 or a compatible npm version
- Angular CLI 11
- Modern Chromium or Chrome for local testing

> Angular 11 is an older toolchain. Newer Node.js releases can introduce OpenSSL, dependency, or build compatibility errors. If a command fails on a current Node.js release, use Node 14 or the Node 12/14 setup expected by Angular 11.

## Installation

```bash
git clone https://github.com/Noreet/kedasgroupDemo-updated.git
cd kedasgroupDemo-updated
npm ci
```

If `npm ci` is not available or the lockfile cannot be resolved in your environment:

```bash
npm install
```

## Running locally

Start the browser development server:

```bash
npm start
```

The default development URL is `http://localhost:4200/`. Angular automatically reloads the page when source files are modified.

You can also call the Angular CLI directly:

```bash
npx ng serve storefront
```

## Available demo routes

| Route | Purpose |
|---|---|
| `/` | Primary home page |
| `/home-two` | Alternative home-page layout |
| `/shop` | Catalog and shop pages |
| `/blog` | Blog listing and article pages |
| `/account` | Login and customer account pages |
| `/site` | Informational site pages |
| `/header-spaceship-variant-one` through `/header-spaceship-variant-three` | Spaceship header demonstrations |
| `/header-classic-variant-one` through `/header-classic-variant-five` | Classic header demonstrations |
| `/mobile-header-variant-one` and `/mobile-header-variant-two` | Mobile header demonstrations |

An unknown route is handled by the project’s page-not-found component.

## API configuration

The application uses API abstractions under `projects/storefront/src/app/api/base` and fake providers under `projects/storefront/src/app/api/fake-api`. The dependency injection module in `fake-api.module.ts` connects the account, blog, country, shop, and vehicle APIs to local implementations.

To connect a real backend:

1. Implement the abstract API classes in `app/api/base`.
2. Replace or extend the providers in `FakeApiModule`.
3. Move HTTP calls into Angular services or API classes.
4. Configure the backend URL and environment-specific values in `projects/storefront/src/environments`.

Do not treat the fake API as a production authentication or payment system.

## Environment and payment configuration

Development settings are in `projects/storefront/src/environments/environment.ts`, and production settings are in `environment.prod.ts`.

The current settings include a PayPal client identifier. Replace it with credentials supplied by your own PayPal account. Never commit live secrets, private keys, or production access tokens to this repository. For real deployments, load environment-specific credentials through a secure build or secret-management process.

## Build and deployment

Create a browser production build:

```bash
npm run build
# Equivalent:
npx ng build storefront --prod
```

The browser output is written to `dist/storefront/browser`.

Build and run server-side rendering:

```bash
npm run build:ssr
npm run serve:ssr
```

Angular Universal outputs the server bundle under `dist/storefront/server`; `serve:ssr` starts `dist/storefront/server/main.js` with Express.

Pre-render configured routes:

```bash
npm run prerender
```

For static hosting, deploy the contents of `dist/storefront/browser`. Configure the host to rewrite application routes to `index.html`. For SSR, deploy the server bundle and run it behind the appropriate Node.js process manager or hosting platform.

## Testing and quality

Run unit tests:

```bash
npm test
# Equivalent:
npx ng test storefront
```

Run end-to-end tests:

```bash
npm run e2e
```

Run TSLint:

```bash
npm run lint
```

The test browser must be available in your environment. Chrome or Chromium is normally required for Karma.

## Development notes

- Feature areas are lazy-loaded through `app-routing.module.ts`.
- Header variants are demonstrated through route-level layout data.
- Shared UI logic is grouped under `modules/shared`.
- Translation resources are stored in `projects/storefront/src/assets/i18n`.
- SCSS header variants are registered in `angular.json`.
- Source maps and optimization settings are controlled by the browser and server build configurations.

---

# Deutsch

## Überblick

**RedParts** ist ein Angular-11-Storefront für Ersatzteile und Fahrzeugzubehör. Das Projekt enthält zwei beispielhafte Startseitenvarianten, mehrere Desktop- und Mobile-Header-Layouts, einen Shop und Produktkatalog, Warenkorb und Wunschliste, Kundenkontoverwaltung, Blogseiten, Fahrzeugsuche, Währungs- und Sprachsteuerung sowie eine lokale Fake-API für die Entwicklung.

Das Repository eignet sich für Frontend-Demos, UI-Prototypen und die spätere Integration mit einem echten Backend. Standardmäßig werden Daten und Kontofunktionen durch Fake-Implementierungen bereitgestellt; die Anwendung kann daher ohne externe Datenbank oder REST-API getestet werden.

## Funktionen

- Responsives Storefront mit Angular und SCSS
- Zwei Startseiten-Layouts
- Mehrere Desktop-Header-Varianten im Spaceship- und Classic-Stil
- Zwei Mobile-Header-Varianten
- Kategorien, Katalogfilter, Suche, Sortierung und fahrzeugbasierte Produktsuche
- Produktdetails, Bildergalerie, Bewertungen, Vergleich, Wunschliste und Schnellansicht
- Warenkorb- und Checkout-Demo
- PayPal-Integrationskomponente
- Kundenkonto, Dashboard, Profil, Bestellungen, Adressen und Passwortverwaltung
- Blog- und Artikelseiten
- Internationalisierung und RTL-Unterstützung
- Server-Side Rendering und Prerendering mit Angular Universal
- Lazy Loading für Feature-Module und wiederverwendbare UI-Komponenten

## Technologien

| Bereich | Technologie |
|---|---|
| Framework | Angular 11 |
| Sprache | TypeScript 4.0 |
| Gestaltung | SCSS und Bootstrap 4 |
| Daten-/Reaktivitätswerkzeuge | RxJS 6 |
| Routing | Angular Router |
| Übersetzung | ngx-translate und MessageFormat |
| UI-Komponenten | Owl Carousel, PhotoSwipe, ngx-toastr |
| Zahlung | ngx-paypal |
| SSR | Angular Universal und Express |
| Unit-Tests | Jasmine und Karma |
| End-to-End-Tests | Protractor |

## Projektstruktur

```text
.
├── projects/storefront/src/
│   ├── app/
│   │   ├── api/                 # API-Verträge und lokale Fake-Implementierungen
│   │   ├── components/          # Root-Komponente der Anwendung
│   │   ├── functions/           # Validatoren und Hilfsfunktionen
│   │   ├── interfaces/          # Gemeinsame TypeScript-Schnittstellen
│   │   ├── modules/
│   │   │   ├── account/         # Anmeldung und Kundenkontoseiten
│   │   │   ├── blog/            # Blog-Routen und Komponenten
│   │   │   ├── header/          # Desktop- und Mobile-Header
│   │   │   ├── home-one/        # Erste Startseitenvariante
│   │   │   ├── home-two/        # Zweite Startseitenvariante
│   │   │   ├── shop/            # Katalog- und Produktseiten
│   │   │   ├── site/            # Informationsseiten
│   │   │   └── shared/          # Gemeinsame Komponenten, Pipes und Direktiven
│   │   └── services/            # Warenkorb, Wunschliste, Vergleich und weitere Services
│   ├── assets/i18n/             # Englisch, RTL-Englisch und Russisch
│   └── environments/            # Entwicklungs- und Produktionskonfiguration
├── angular.json                 # Angular-Projekte und Build-Ziele
├── package.json                 # Abhängigkeiten und npm-Skripte
└── package-lock.json            # Reproduzierbare Abhängigkeitsversionen
```

## Voraussetzungen

- Node.js 12 oder 14 für die beste Kompatibilität mit Angular 11
- npm 6 oder eine kompatible npm-Version
- Angular CLI 11
- Modernes Chromium oder Chrome für lokale Tests

> Angular 11 ist eine ältere Toolchain. Neuere Node.js-Versionen können OpenSSL-, Abhängigkeits- oder Build-Probleme verursachen. Bei Fehlern mit einer aktuellen Node.js-Version sollte Node 12 oder 14 verwendet werden.

## Installation

```bash
git clone https://github.com/Noreet/kedasgroupDemo-updated.git
cd kedasgroupDemo-updated
npm ci
```

Falls `npm ci` nicht funktioniert:

```bash
npm install
```

## Lokale Entwicklung

```bash
npm start
```

Die Anwendung ist standardmäßig unter `http://localhost:4200/` erreichbar und wird bei Quellcodeänderungen automatisch neu geladen.

Direkter Angular-CLI-Aufruf:

```bash
npx ng serve storefront
```

## Demo-Routen

| Route | Zweck |
|---|---|
| `/` | Haupt-Startseite |
| `/home-two` | Alternative Startseite |
| `/shop` | Shop- und Katalogseiten |
| `/blog` | Blog und Artikel |
| `/account` | Anmeldung und Kundenkonto |
| `/site` | Informationsseiten |
| `/header-spaceship-variant-one` bis `/header-spaceship-variant-three` | Spaceship-Header-Demos |
| `/header-classic-variant-one` bis `/header-classic-variant-five` | Classic-Header-Demos |
| `/mobile-header-variant-one` und `/mobile-header-variant-two` | Mobile-Header-Demos |

Unbekannte Routen werden von der Not-Found-Seite behandelt.

## API-Konfiguration

Die Anwendung verwendet abstrakte API-Verträge in `projects/storefront/src/app/api/base` und lokale Implementierungen in `projects/storefront/src/app/api/fake-api`. `FakeApiModule` verbindet Account-, Blog-, Länder-, Shop- und Fahrzeugdaten mit lokalen Diensten.

Für ein echtes Backend:

1. Die abstrakten API-Klassen in `app/api/base` implementieren.
2. Die Provider in `FakeApiModule` ersetzen oder erweitern.
3. HTTP-Aufrufe in Angular-Services oder API-Klassen verschieben.
4. Backend-Adressen und umgebungsspezifische Werte in `projects/storefront/src/environments` konfigurieren.

Die Fake-API ist kein produktionsreifen Authentifizierungs- oder Zahlungssystem.

## Umgebungs- und Zahlungskonfiguration

Die Entwicklungskonfiguration befindet sich in `projects/storefront/src/environments/environment.ts`; die Produktionskonfiguration in `environment.prod.ts`.

Die Dateien enthalten eine PayPal-Client-ID. Diese muss durch Zugangsdaten des jeweiligen PayPal-Kontos ersetzt werden. Live-Geheimnisse, private Schlüssel oder Produktions-Access-Tokens dürfen nicht in das Repository eingecheckt werden. Für reale Deployments sollten Zugangsdaten über sichere Build- oder Secret-Management-Prozesse bereitgestellt werden.

## Build und Deployment

Produktions-Build für den Browser:

```bash
npm run build
# Oder:
npx ng build storefront --prod
```

Die Browser-Dateien werden unter `dist/storefront/browser` erzeugt.

Server-Side Rendering bauen und starten:

```bash
npm run build:ssr
npm run serve:ssr
```

Angular Universal erstellt das Server-Bundle unter `dist/storefront/server`. `serve:ssr` startet `dist/storefront/server/main.js` mit Express.

Konfigurierte Routen vorab rendern:

```bash
npm run prerender
```

Für statisches Hosting muss der Inhalt von `dist/storefront/browser` bereitgestellt werden. Anwendungsrouten müssen auf `index.html` umgeschrieben werden. Für SSR werden das Server-Bundle und eine Node.js-Laufzeitumgebung benötigt.

## Tests und Qualität

Unit-Tests:

```bash
npm test
```

End-to-End-Tests:

```bash
npm run e2e
```

TSLint prüfen:

```bash
npm run lint
```

Für Karma wird ein verfügbarer Chrome- oder Chromium-Browser benötigt.

## Hinweise für die Entwicklung

- Feature-Bereiche werden über `app-routing.module.ts` lazy geladen.
- Header-Varianten werden über Routingdaten gesteuert.
- Gemeinsame UI-Funktionen befinden sich unter `modules/shared`.
- Übersetzungen liegen in `projects/storefront/src/assets/i18n`.
- SCSS-Varianten der Header sind in `angular.json` registriert.
- Source Maps und Optimierung werden in den Browser- und Server-Build-Konfigurationen gesteuert.

---

# العربية

## نظرة عامة

**RedParts** واجهة متجر إلكتروني مبنية باستخدام Angular 11 لقطع غيار السيارات وإكسسوارات المركبات. يتضمن المشروع تصميمين تجريبيين للصفحة الرئيسية، ونماذج متعددة لرؤوس الصفحات على سطح المكتب والجوال، ومتجرًا وكتالوج منتجات، وسلة مشتريات وقائمة رغبات، وإدارة حساب العميل، والمدونة، واختيار المركبات، والتحكم بالعملات واللغات، وطبقة API وهمية للتطوير المحلي.

المستودع مناسب للعروض التوضيحية للواجهة الأمامية، ونماذج تجربة المستخدم، وربطه لاحقًا بخدمة خلفية حقيقية. يستخدم التطبيق افتراضيًا بيانات وهمية داخل الذاكرة للحسابات والمتجر والمدونة والدول والمركبات، ولذلك يمكن تشغيله دون قاعدة بيانات أو REST API خارجيين.

## المميزات

- واجهة متجر متجاوبة مبنية بـ Angular وSCSS
- تصميمان للصفحة الرئيسية
- عدة رؤوس لسطح المكتب بتصميمي Spaceship وClassic
- تصميمان لرأس الهاتف المحمول
- تصنيفات المنتجات والفلاتر والبحث والترتيب واختيار المركبة
- تفاصيل المنتج ومعرض الصور والتقييمات والمقارنة وقائمة الرغبات والعرض السريع
- تجريب سلة التسوق والدفع
- مكوّن تكامل PayPal
- لوحة الحساب، والملف الشخصي، والطلبات والعناوين وتغيير كلمة المرور
- صفحات المدونة والمقالات
- دعم تعدد اللغات واتجاه RTL
- دعم العرض من جانب الخادم (SSR) والمعالجة المسبقة عبر Angular Universal
- تحميل الوحدات الفرعية عند الحاجة ومكونات واجهة قابلة لإعادة الاستخدام

## التقنيات المستخدمة

| المجال | التقنية |
|---|---|
| إطار العمل | Angular 11 |
| اللغة | TypeScript 4.0 |
| التنسيق | SCSS وBootstrap 4 |
| البرمجة التفاعلية | RxJS 6 |
| المسارات | Angular Router |
| الترجمة | ngx-translate وMessageFormat |
| مكونات واجهة | Owl Carousel وPhotoSwipe وngx-toastr |
| الدفع | ngx-paypal |
| عرض الخادم | Angular Universal وExpress |
| اختبارات الوحدة | Jasmine وKarma |
| اختبارات من طرف إلى طرف | Protractor |

## بنية المشروع

```text
.
├── projects/storefront/src/
│   ├── app/
│   │   ├── api/                 # عقود API وتنفيذاتها الوهمية
│   │   ├── components/          # المكوّن الجذري للتطبيق
│   │   ├── functions/           # المدققات ودوال المساعدة
│   │   ├── interfaces/          # واجهات TypeScript المشتركة
│   │   ├── modules/
│   │   │   ├── account/         # تسجيل الدخول والحساب والطلبات
│   │   │   ├── blog/            # مسارات المدونة ومكوّناتها
│   │   │   ├── header/          # رؤوس سطح المكتب والجوال
│   │   │   ├── home-one/        # تصميم الصفحة الرئيسية الأول
│   │   │   ├── home-two/        # تصميم الصفحة الرئيسية الثاني
│   │   │   ├── shop/            # صفحات المتجر والمنتجات
│   │   │   ├── site/            # الصفحات التعريفية
│   │   │   └── shared/          # المكوّنات والأدوات المشتركة
│   │   └── services/            # السلة والمفضلة والمقارنة وغيرها
│   ├── assets/i18n/             # ملفات الترجمة الإنجليزية وRTL والروسية
│   └── environments/            # إعدادات التطوير والإنتاج
├── angular.json                 # مشاريع Angular وأهداف البناء
├── package.json                 # الاعتماديات وأوامر npm
└── package-lock.json            # إصدارات اعتماديات قابلة لإعادة الإنتاج
```

## المتطلبات

- Node.js الإصدار 12 أو 14 لبيئة متوافقة قدر الإمكان مع Angular 11
- npm الإصدار 6 أو إصدار متوافق
- Angular CLI الإصدار 11
- متصفح حديث من Chrome أو Chromium للاختبارات

> Angular 11 toolchain قديم نسبيًا. قد تتسبب إصدارات Node.js الحديثة في مشاكل مع OpenSSL أو الاعتماديات أو عملية البناء. عند حدوث أخطاء، استخدم Node.js 12 أو 14.

## التثبيت

```bash
git clone https://github.com/Noreet/kedasgroupDemo-updated.git
cd kedasgroupDemo-updated
npm ci
```

إذا لم تعمل الأوامر أعلاه أو تعذر حل ملف القفل:

```bash
npm install
```

## التشغيل محليًا

```bash
npm start
```

يفتح التطبيق افتراضيًا على `http://localhost:4200/` ويعاد تحميل الصفحة تلقائيًا عند تعديل الملفات.

تشغيل مباشر عبر Angular CLI:

```bash
npx ng serve storefront
```

## مسارات العرض

| المسار | الوظيفة |
|---|---|
| `/` | الصفحة الرئيسية الأساسية |
| `/home-two` | تصميم البديل للصفحة الرئيسية |
| `/shop` | صفحات المتجر والكتالوج |
| `/blog` | المدونة والمقالات |
| `/account` | تسجيل الدخول والحساب |
| `/site` | الصفحات التعريفية |
| `/header-spaceship-variant-one` إلى `/header-spaceship-variant-three` | عروض رؤوس Spaceship |
| `/header-classic-variant-one` إلى `/header-classic-variant-five` | عروض رؤوس Classic |
| `/mobile-header-variant-one` و`/mobile-header-variant-two` | عروض رؤوس الجوال |

يتم التعامل مع المسارات غير المعروفة عبر مكوّن صفحة عدم العثور.

## إعداد API

يعتمد التطبيق على العقود المجردة داخل `projects/storefront/src/app/api/base` والتنفيذات المحلية داخل `projects/storefront/src/app/api/fake-api`. يربط `FakeApiModule` خدمات الحساب والمدونة والدول والمتجر والمركبات بتنفيذات وهمية.

لربط خدمة خلفية حقيقية:

1. نفّذ فئات API المجردة داخل `app/api/base`.
2. استبدل مزودي Fake API أو وسّعهم.
3. انقل استدعاءات HTTP إلى خدمات Angular أو فئات API.
4. اضبط عنوان الخادم والقيم الخاصة بكل بيئة داخل `projects/storefront/src/environments`.

لا تستخدم Fake API كنظام مصادقة أو دفع للإنتاج.

## إعداد البيئة والدفع

إعدادات التطوير موجودة في `projects/storefront/src/environments/environment.ts`، وإعدادات الإنتاج في `environment.prod.ts`.

الملف الحالي يحتوي على معرّف عميل PayPal تجريبيًا. استبدله ببيانات حساب PayPal الخاص بك. لا تحفظ الأسرار الحية أو المفاتيح الخاصة أو رموز وصول الإنتاج في المستودع. في النشر الحقيقي، استخدم إدارة أسرار آمنة أو متغيرات بيئة خاصة بعملية البناء.

## البناء والنشر

إنشاء نسخة إنتاج للمتصفح:

```bash
npm run build
# أو:
npx ng build storefront --prod
```

تظهر ملفات المتصفح في `dist/storefront/browser`.

بناء وتشغيل العرض من جانب الخادم:

```bash
npm run build:ssr
npm run serve:ssr
```

ينشئ Angular Universal حزمة الخادم في `dist/storefront/server`، ويشغل الأمر `serve:ssr` الملف `dist/storefront/server/main.js` عبر Express.

المعالجة المسبقة للمسارات المحددة:

```bash
npm run prerender
```

للاستضافة الثابتة، ارفع محتويات `dist/storefront/browser` واضبط الخادم لإعادة توجيه مسارات التطبيق إلى `index.html`. أما للـSSR فيجب نشر حزمة الخادم وتشغيلها باستخدام Node.js ومدير عمليات مناسب أو منصة استضافة تدعم الخوادم.

## الاختبارات والجودة

تشغيل اختبارات الوحدة:

```bash
npm test
```

تشغيل اختبارات الطرف إلى الطرف:

```bash
npm run e2e
```

تشغيل TSLint:

```bash
npm run lint
```

يتطلب Karma توفر Chrome أو Chromium في بيئة الاختبار.

## ملاحظات التطوير

- يتم تحميل وحدات الميزات عند الحاجة عبر `app-routing.module.ts`.
- تتغير تصميمات الرؤوس بحسب بيانات المسار.
- توجد منطقيات واجهة المستخدم المشتركة تحت `modules/shared`.
- ملفات الترجمة في `projects/storefront/src/assets/i18n`.
- يتم تسجيل تنسيقات رؤوس SCSS في `angular.json`.
- تتحكم إعدادات البناء في توليد Source Maps والتحسينات.
