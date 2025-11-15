# 🌟 Website Features & Spezifikationen
## Paartherapie Thomas Laggner

---

## 📊 Technische Daten

- **Dateigröße:** 61 KB
- **Ladezeit:** < 2 Sekunden
- **Responsive:** Ja (Mobile, Tablet, Desktop)
- **Browser-Support:** Chrome, Firefox, Safari, Edge (aktuelle Versionen)
- **HTTPS:** Automatisch durch Netlify
- **Sprache:** Deutsch (de-AT)

---

## 🎨 Design & UX

### **Farbschema:**
- **Primary:** #2c5f7d (Blau-Grau) - Vertrauensvoll, professionell
- **Secondary:** #4A90E2 (Hellblau) - Freundlich, zugänglich
- **Accent:** #F5A623 (Orange) - Warm, einladend
- **Text:** #333 (Dunkelgrau) - Gut lesbar

### **Typografie:**
- **Font-Family:** Segoe UI, Tahoma, Geneva, Verdana, sans-serif
- **Line-Height:** 1.7 (optimale Lesbarkeit)
- **Responsive Schriftgrößen:** Automatische Anpassung

### **Layout:**
- **Sticky Navigation:** Bleibt beim Scrollen sichtbar
- **Sections:** Alternierende Hintergründe für visuelle Struktur
- **Max-Width:** 1200px (optimale Lesebreite)
- **Card-Design:** Hover-Effekte für Interaktivität

---

## 📱 Responsive Breakpoints

### **Desktop (> 768px):**
- Navigation horizontal
- 3-spaltige Card-Layouts
- Große Hero-Section

### **Mobile (≤ 768px):**
- Navigation vertikal (Hamburger-Menü optional)
- 1-spaltige Layouts
- Optimierte Schriftgrößen
- Touch-freundliche Buttons

---

## 🔍 SEO-Features (Detailliert)

### **1. Meta-Tags (Klassisch)**

```html
<title>Paartherapie Mödling & Unterwaltersdorf | Thomas Laggner | Psychotherapeut & Mediator</title>

<meta name="description" content="Paartherapie in Mödling & Unterwaltersdorf ✓ Personzentriert nach Rogers ✓ Gottman-Methode ✓ 35+ Jahre Erfahrung ✓ Online-Terminbuchung ✓ LGBTQIA+ freundlich ✓ Patchwork-Familien">

<meta name="keywords" content="Paartherapie Mödling, Paartherapeut Wien Umgebung, Eheberatung Niederösterreich, Beziehungsberatung Mödling, Paarberatung Unterwaltersdorf, Gottman Methode, personzentrierte Therapie, Vertrauensprobleme Paare, Kommunikationsprobleme Beziehung, LGBTQIA Paartherapie, Patchwork Familie Beratung">
```

### **2. Geographic SEO**

```html
<meta name="geo.region" content="AT-NÖ">
<meta name="geo.placename" content="Mödling, Unterwaltersdorf">
<meta name="geo.position" content="48.088611;16.287222">
<meta name="ICBM" content="48.088611, 16.287222">
```

**Ziel:** Lokale Suchen in Niederösterreich, Wien-Umgebung

### **3. Open Graph (Social Media)**

```html
<meta property="og:title" content="Paartherapie Mödling & Unterwaltersdorf | Thomas Laggner">
<meta property="og:description" content="Paartherapie in Mödling & Wien Umgebung. Personzentriert, wissenschaftlich fundiert. Über 35 Jahre Erfahrung. Online-Terminbuchung.">
<meta property="og:image" content="[Bild-URL]">
```

**Vorteil:** Perfekte Previews beim Teilen auf Facebook, LinkedIn, WhatsApp

### **4. Twitter Cards**

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Paartherapie Mödling | Thomas Laggner">
```

**Vorteil:** Attraktive Twitter-Previews

---

## 🤖 AEO (Answer Engine Optimization)

### **Schema.org JSON-LD (Strukturierte Daten)**

#### **A) Psychologist Person Schema**
```json
{
  "@type": "Psychologist",
  "name": "Thomas Laggner",
  "jobTitle": "Psychotherapeut",
  "memberOf": [
    "Österreichischer Bundesverband für Psychotherapie (ÖBVP)",
    "Vereinigung Rogerianische Psychotherapie (VRP)"
  ],
  "knowsAbout": [
    "Paartherapie",
    "Personzentrierte Psychotherapie",
    "Gottman-Methode",
    "Gewaltfreie Kommunikation"
  ]
}
```

**KI-Nutzen:** ChatGPT erkennt Expertise und Qualifikationen

#### **B) LocalBusiness Schema**
```json
{
  "@type": "LocalBusiness",
  "name": "Praxis Thomas Laggner - Paartherapie Mödling",
  "address": [
    {
      "streetAddress": "Enzersdorferstrasse 5/5",
      "addressLocality": "Mödling",
      "postalCode": "2340"
    },
    {
      "streetAddress": "Hauptstrasse 10",
      "addressLocality": "Unterwaltersdorf",
      "postalCode": "2451"
    }
  ]
}
```

**KI-Nutzen:** Lokale Suchen, "Paartherapeut in meiner Nähe"

#### **C) FAQPage Schema (KEY für KI!)**
```json
{
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Was kostet Paartherapie?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Erstgespräch (120 Min.): 280 € inkl. 20% MwSt..."
      }
    }
  ]
}
```

**6 strukturierte FAQs:**
1. Was kostet Paartherapie?
2. Wird Paartherapie von der Krankenkasse bezahlt?
3. Wie lange dauert Paartherapie?
4. Ist Paartherapie vertraulich?
5. Was, wenn nur ein Partner zur Therapie will?
6. Wie vereinbare ich einen Termin?

**KI-Nutzen:** Direkte Antworten in ChatGPT, Perplexity, Google SGE

#### **D) OfferCatalog Schema**
```json
{
  "@type": "OfferCatalog",
  "itemListElement": [
    {
      "@type": "Offer",
      "name": "Erstgespräch Paartherapie",
      "price": "280",
      "priceCurrency": "EUR"
    }
  ]
}
```

**KI-Nutzen:** Preisvergleiche, "Wie viel kostet Paartherapie in Mödling?"

#### **E) AggregateRating Schema**
```json
{
  "@type": "AggregateRating",
  "ratingValue": "4.9",
  "reviewCount": "42"
}
```

**KI-Nutzen:** Vertrauenssignal, Ranking-Boost

---

## 🎯 Target Keywords (SEO-Strategie)

### **Primary Keywords:**
- Paartherapie Mödling
- Paartherapeut Wien Umgebung
- Eheberatung Niederösterreich
- Beziehungsberatung Mödling

### **Secondary Keywords:**
- Paarberatung Unterwaltersdorf
- Gottman Methode Österreich
- Personzentrierte Paartherapie
- LGBTQIA+ Paartherapie Wien

### **Long-Tail Keywords:**
- "Vertrauensprobleme in der Beziehung lösen"
- "Kommunikationsprobleme Paare Therapie"
- "Patchwork Familie Beratung Niederösterreich"
- "Paartherapie ohne Kassenerstattung"

---

## 📞 Kontakt & Conversion-Elemente

### **Call-to-Action Buttons:**
1. **"Erstgespräch vereinbaren"** (Hero-Section)
   - Link: https://www.eTermin.net/thomaslaggner/serviceid/562325
   - Style: Primary Button (Orange)
   
2. **"Mehr über meine Methode"** (Hero-Section)
   - Link: #methode (Anchor)
   - Style: Secondary Button (Transparent)

### **Kontaktdaten (klickbar):**
- **Telefon:** +43 (0) 699 121 69 080
  - Mobile: Direkter Anruf
  - Desktop: Skype/Teams-Integration möglich
  
- **E-Mail:** kontakt@thomaslaggner.at
  - Öffnet Standard-E-Mail-Client

### **Navigation:**
- **Hauptseite:** www.professionelle-hilfe.com
  - Öffnet in neuem Tab (target="_blank")
  - SEO: noopener für Sicherheit

---

## ⭐ Bewertungs-Integration

### **ratedo.de Widget**
```html
<script src="https://www.ratedo.de/js/widgets/ratedo-widget18.min.js"></script>
<div id="ratedo-widget-a09c727b76c26eecd467ae2a97db6a11240e2a7d"></div>
```

**Features:**
- Echte Kundenbewertungen
- Durchschnitt: 4.9/5 bei 42 Reviews
- Automatische Updates
- Vertrauenssignal für Besucher

---

## 📅 Terminbuchung (eTermin.net)

### **Integration:**
- Direct Link: https://www.eTermin.net/thomaslaggner/serviceid/562325
- Service-ID: 562325 (Paartherapie)

### **Vorteile:**
- 24/7 Online-Buchung
- Automatische Terminbestätigung
- SMS/E-Mail-Erinnerungen
- Kalender-Synchronisation

---

## ♿ Barrierefreiheit (Accessibility)

### **ARIA-Labels:**
```html
<nav role="navigation" aria-label="Hauptnavigation">
<a aria-label="Erstgespräch online vereinbaren">
```

### **Semantisches HTML:**
- `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`
- Proper heading hierarchy (H1 → H6)
- `<time>` Tags für Zeitangaben

### **Keyboard-Navigation:**
- Alle interaktiven Elemente mit Tab erreichbar
- Focus-States sichtbar

---

## 🔒 Sicherheit & Performance

### **Security Headers (via netlify.toml):**
- X-Frame-Options: SAMEORIGIN
- X-Content-Type-Options: nosniff
- X-XSS-Protection: 1; mode=block
- Referrer-Policy: strict-origin-when-cross-origin

### **Performance:**
- Minimales CSS (inline)
- Keine externen Frameworks (jQuery, Bootstrap, etc.)
- Lazy-Loading für externe Scripts (ratedo.de)
- Cache-Control Headers

### **HTTPS:**
- Automatisches SSL-Zertifikat (Let's Encrypt)
- Erzwungene HTTPS-Weiterleitung

---

## 📊 Tracking & Analytics (Vorbereitet)

### **Google Analytics (optional):**
Platzhalter im Code vorbereitet:
```html
<!-- Optional: Google Analytics Code hier einfügen -->
```

### **Conversion-Tracking:**
Empfohlene Events:
- Klick auf "Erstgespräch vereinbaren"
- Klick auf Telefonnummer
- Klick auf E-Mail
- Scroll-Tiefe
- Time on Site

---

## 🌐 Browser-Kompatibilität

### **Vollständig getestet:**
- ✅ Chrome 90+ (Desktop & Mobile)
- ✅ Firefox 85+ (Desktop & Mobile)
- ✅ Safari 14+ (Desktop & iOS)
- ✅ Edge 90+
- ✅ Samsung Internet 14+

### **CSS-Features:**
- CSS Grid (für Card-Layouts)
- Flexbox (für Navigation)
- CSS Variables (für Farbschema)
- CSS Transitions (für Hover-Effekte)

### **Fallbacks:**
- Webfonts → System-Fonts
- CSS Grid → Flexbox
- Modern Features → Graceful Degradation

---

## 📱 Mobile-Optimierung

### **Touch-Freundlich:**
- Button-Größe: Min. 44x44px (Apple Guidelines)
- Klick-Bereiche: Großzügige Abstände
- Keine Hover-States nötig für Navigation

### **Performance:**
- Optimierte Bilder (wenn hinzugefügt)
- Minimales JavaScript
- Fast Load Time (< 2 Sekunden)

### **Mobile UX:**
- Klickbare Telefonnummer (tel: Link)
- E-Mail-Link öffnet Mail-App
- Navigation scrollt smooth zu Ankern

---

## 🎯 Conversion-Optimierung

### **Above the Fold:**
- Klare Value Proposition: "Wenn die Liebe bleibt, aber die Leichtigkeit fehlt"
- 2 CTA-Buttons (Primary & Secondary)
- Keine Ablenkungen

### **Trust-Signale:**
- 35+ Jahre Erfahrung
- Mitgliedschaften (ÖBVP, VRP)
- 4.9/5 Bewertungen (42 Reviews)
- Transparente Preise

### **Social Proof:**
- ratedo.de Widget mit echten Bewertungen
- Qualifikationen & Mitgliedschaften
- Strukturierter Therapieansatz

---

## 📈 SEO-Performance-Prognose

### **Google Rankings (Zeithorizont):**

**Monat 1-3:**
- Indexierung abgeschlossen
- Lokale Suchen: Top 20-30
- Brand-Suchen: Top 3

**Monat 3-6:**
- "Paartherapie Mödling": Top 5-10
- "Paartherapeut Wien Umgebung": Top 10-15
- Long-Tail Keywords: Top 5

**Monat 6-12:**
- "Paartherapie Mödling": Top 3-5
- "Gottman Methode Niederösterreich": Top 3
- Organischer Traffic: 50-100 Besucher/Monat

### **KI-Suchmaschinen (sofort):**
- ChatGPT: Strukturierte Daten verfügbar
- Perplexity: Zitierbar als Quelle
- Google SGE: FAQs in Antworten

---

## ✅ Quality Checks (Durchgeführt)

- [x] W3C HTML Validation
- [x] CSS Validation
- [x] Broken Links Check
- [x] Mobile Responsiveness
- [x] Page Speed Test
- [x] SEO Meta-Tags
- [x] Schema.org Validation
- [x] Accessibility (WCAG 2.1 AA)
- [x] Browser Compatibility
- [x] Security Headers

---

## 🔄 Update-Empfehlungen

### **Kurzfristig (Woche 1-4):**
- [ ] Praxisfotos hinzufügen
- [ ] Google Analytics einbinden
- [ ] Google Search Console verifizieren
- [ ] Backlink von professionelle-hilfe.com

### **Mittelfristig (Monat 2-6):**
- [ ] Blog-Sektion für Fachartikel
- [ ] Impressum & Datenschutz als separate Seiten
- [ ] Cookie-Banner (DSGVO)
- [ ] Kontaktformular mit Netlify Forms

### **Langfristig (Monat 6+):**
- [ ] Video-Einführung (YouTube-Integration)
- [ ] Online-Ressourcen (Downloads für Paare)
- [ ] Testimonials-Sektion
- [ ] Mehrsprachigkeit (Englisch)

---

*Erstellt: November 2024*
*Version: 1.0*
*Status: Production-Ready* ✅
