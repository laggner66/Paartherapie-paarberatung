# ✅ Deployment Checklist
## Paartherapie-Website Thomas Laggner

**Ziel:** Erfolgreicher Launch auf Netlify

---

## 📋 VOR dem Deployment

### **Dateien vorbereitet:**
- [ ] **index.html** (61 KB) vorhanden
- [ ] **netlify.toml** vorhanden
- [ ] **_redirects** vorhanden
- [ ] **robots.txt** vorhanden
- [ ] Alle Dokumentationen gelesen

### **Netlify Account:**
- [ ] Account erstellt auf https://www.netlify.com
- [ ] E-Mail verifiziert
- [ ] Eingeloggt

---

## 🚀 WÄHREND des Deployments

### **Option A: Drag & Drop**
- [ ] "Add new site" geklickt
- [ ] "Deploy manually" gewählt
- [ ] Alle 7 Dateien aus `netlify-deploy` Ordner gezogen
- [ ] "Deploying" Status beobachtet
- [ ] "Published" Status abgewartet

### **Option B: GitHub**
- [ ] GitHub Repository erstellt
- [ ] Alle Dateien hochgeladen
- [ ] Netlify mit GitHub verbunden
- [ ] Repository ausgewählt
- [ ] Deploy gestartet

---

## 🌐 NACH dem Deployment

### **Sofort-Tests (5 Minuten):**
- [ ] Website-URL öffnet sich
- [ ] Layout sieht korrekt aus (Desktop)
- [ ] Layout sieht korrekt aus (Mobile/Tablet)
- [ ] **Navigation:** Link zu "Hauptseite" funktioniert → www.professionelle-hilfe.com
- [ ] Alle Anchor-Links funktionieren (#wann, #methode, #ablauf, etc.)
- [ ] **eTermin-Link** öffnet Buchungsseite
- [ ] **ratedo.de Widget** wird angezeigt (2-3 Min. warten!)
- [ ] **Telefon-Link** öffnet Telefon-App (Mobile)
- [ ] **E-Mail-Link** öffnet E-Mail-Client
- [ ] Preise korrekt dargestellt (280 €, 140 €)

### **Technische Tests (10 Minuten):**
- [ ] **robots.txt** erreichbar: `https://ihre-site.netlify.app/robots.txt`
- [ ] **HTTPS aktiv** (Schloss-Symbol im Browser)
- [ ] **SSL-Zertifikat** gültig (kann 5-10 Min. dauern)
- [ ] Hard Refresh auf verschiedenen Geräten (Strg+F5)
- [ ] Browser-Konsole auf Fehler prüfen (F12)

---

## 🔍 SEO-Setup (1 Stunde)

### **Google Search Console:**
- [ ] Zu https://search.google.com/search-console gehen
- [ ] Property hinzufügen (URL-Präfix)
- [ ] Verifizierung durchführen (HTML-Tag oder DNS)
- [ ] Sitemap einreichen: `https://ihre-site.netlify.app/sitemap.xml`
- [ ] URL-Inspektion für index.html durchführen
- [ ] "Indexierung beantragen"

### **Google My Business (falls vorhanden):**
- [ ] GMB-Profil aufrufen
- [ ] Neue Website-URL hinzufügen
- [ ] Als "Terminbuchungslink" setzen
- [ ] Beitrag mit neuer Paartherapie-Seite posten

### **Backlink von Hauptseite:**
- [ ] Auf www.professionelle-hilfe.com einloggen
- [ ] Link zur Paartherapie-Seite prominent platzieren
- [ ] Anchor-Text: "Spezialisiert auf Paartherapie"
- [ ] Link prüfen

---

## 🌐 Custom Domain (Optional, 1 Tag)

### **Wenn gewünschte Subdomain:**
Beispiel: `paartherapie.thomaslaggner.at`

### **Bei Ihrem Domain-Provider:**
- [ ] DNS-Verwaltung öffnen
- [ ] Neuen CNAME-Eintrag erstellen:
  ```
  Type:  CNAME
  Name:  paartherapie
  Value: ihre-netlify-site.netlify.app
  TTL:   3600
  ```
- [ ] Änderungen speichern

### **In Netlify:**
- [ ] "Domain settings" öffnen
- [ ] "Add custom domain"
- [ ] Domain eingeben (z.B. `paartherapie.thomaslaggner.at`)
- [ ] Verifizierung abwarten (grüner Haken)
- [ ] SSL-Zertifikat für Custom Domain abwarten (10-30 Min.)

### **Nach DNS-Propagation (24-48h):**
- [ ] Custom Domain öffnet Website
- [ ] HTTPS funktioniert
- [ ] Weiterleitung von netlify.app-URL (optional)

---

## 📊 Analytics (Optional)

### **Google Analytics:**
- [ ] Google Analytics Account erstellen
- [ ] Property für Website anlegen
- [ ] Tracking-Code erhalten
- [ ] In `index.html` vor `</head>` einfügen
- [ ] Re-Deploy durchführen
- [ ] Echtzeit-Tracking testen

### **Netlify Analytics (kostenpflichtig):**
- [ ] In Netlify: "Analytics" aktivieren
- [ ] Vorteil: Keine Cookies, kein Banner nötig
- [ ] Kosten: $9/Monat

---

## 🔒 Rechtliches (Wichtig!)

### **DSGVO-Konformität:**
- [ ] **Impressum erstellen** (Pflicht in Österreich!)
  - Name, Adresse, Kontakt
  - Berufsbezeichnung & Kammerzugehörigkeit
  - UID-Nummer (falls vorhanden)
  
- [ ] **Datenschutzerklärung erstellen**
  - Hosting (Netlify)
  - eTermin.net (Datenverarbeitung)
  - ratedo.de Widget
  - Google Analytics (falls verwendet)
  
- [ ] **Cookie-Banner** (falls Analytics verwendet)
  - Consent-Tool einbinden
  - Opt-In für Tracking-Cookies

### **Links hinzufügen:**
- [ ] Impressum-Link im Footer
- [ ] Datenschutz-Link im Footer
- [ ] Beide Seiten erstellen und hochladen

---

## 📢 Marketing (Launch-Phase)

### **Social Media:**
- [ ] Ankündigungs-Post auf LinkedIn
- [ ] Ankündigung auf Facebook (falls vorhanden)
- [ ] Instagram-Story mit Link (falls vorhanden)

### **E-Mail-Newsletter:**
- [ ] Bestehende Klienten informieren
- [ ] Newsletter mit neuer Paartherapie-Seite

### **Lokale Netzwerke:**
- [ ] Ärztenetzwerk informieren
- [ ] Kooperationspartner benachrichtigen
- [ ] Visitenkarten aktualisieren (QR-Code?)

---

## 🔄 Monitoring (Erste Woche)

### **Täglich prüfen:**
- [ ] Website erreichbar
- [ ] Keine Fehler in Netlify-Dashboard
- [ ] eTermin-Buchungen funktionieren
- [ ] E-Mails/Anrufe von Website-Besuchern

### **Wöchentlich prüfen:**
- [ ] Google Search Console: Indexierte Seiten
- [ ] Netlify Analytics: Besucherzahlen
- [ ] ratedo.de: Neue Bewertungen

---

## 🎯 30-Tage-Plan

### **Woche 1:**
- [x] Website live schalten
- [ ] Google Search Console einrichten
- [ ] Backlinks setzen
- [ ] Social Media Ankündigungen

### **Woche 2:**
- [ ] Impressum & Datenschutz hinzufügen
- [ ] Praxisfotos integrieren
- [ ] Google Analytics (optional)

### **Woche 3:**
- [ ] SEO-Performance prüfen
- [ ] Erste Indexierung in Google
- [ ] Traffic-Analyse

### **Woche 4:**
- [ ] Feedback sammeln (Besucher, Klienten)
- [ ] Optimierungen basierend auf Daten
- [ ] Weitere Backlinks aufbauen

---

## 🆘 Notfall-Kontakte

### **Technische Probleme:**
- **Netlify Support:** https://www.netlify.com/support/
- **Netlify Status:** https://www.netlifystatus.com
- **Community Forum:** https://answers.netlify.com

### **DNS-Probleme:**
- **Ihr Domain-Provider Support**
- **DNS-Checker:** https://dnschecker.org

---

## ✅ Launch-Freigabe

**Website ist bereit für Go-Live, wenn:**

- [x] Alle Dateien hochgeladen
- [x] Website lädt korrekt
- [x] Alle Links funktionieren
- [x] Mobile-optimiert
- [x] HTTPS aktiv
- [ ] Impressum & Datenschutz vorhanden (rechtlich erforderlich!)
- [x] Google Search Console eingerichtet
- [x] Backlink von Hauptseite gesetzt

**Status:** 🟡 **Fast bereit** (nur Impressum/Datenschutz fehlen noch)

---

## 🎉 Nach erfolgreichem Launch

**Gratulation!** Ihre Paartherapie-Website ist live!

**Nächste Schritte:**
1. Feiern Sie den Launch! 🎊
2. Beobachten Sie erste Besucher in Analytics
3. Sammeln Sie Feedback
4. Optimieren Sie basierend auf Daten
5. Bauen Sie kontinuierlich Content auf (Blog, FAQs)

---

**Viel Erfolg mit Ihrer neuen Online-Präsenz!** 🚀

---

*Erstellt: November 2024*
*Version: 1.0*
