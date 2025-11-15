# 🚀 Netlify Deployment-Anleitung für Ihre Paartherapie-Website

## 📋 Vorbereitung

Sie haben bereits:
✅ **paartherapie_website_seo.html** - Ihre vollständig SEO-optimierte Website
✅ Link zur Hauptseite (www.professionelle-hilfe.com) im Menü integriert

## 🎯 Schritt-für-Schritt-Anleitung

### **Option A: Drag & Drop Deploy (einfachste Methode)**

1. **Netlify Account erstellen**
   - Gehen Sie zu: https://www.netlify.com
   - Klicken Sie auf "Sign up" (kostenloser Account)
   - Registrieren Sie sich mit E-Mail, GitHub oder GitLab

2. **Website-Datei vorbereiten**
   - Benennen Sie `paartherapie_website_seo.html` um in: **`index.html`**
   - Dies ist wichtig, damit Netlify die Datei als Startseite erkennt

3. **Website hochladen**
   - Loggen Sie sich in Netlify ein
   - Klicken Sie auf "Add new site" → "Deploy manually"
   - **Ziehen Sie die `index.html` direkt in das Drag & Drop-Feld**
   - Netlify generiert automatisch eine URL wie: `https://random-name-12345.netlify.app`

4. **Custom Domain einrichten (optional)**
   - Im Netlify Dashboard: "Domain settings"
   - Klicken Sie "Add custom domain"
   - Empfehlung: `paartherapie.thomaslaggner.at` oder `paartherapie.professionelle-hilfe.com`
   - Folgen Sie den DNS-Anweisungen von Netlify

---

### **Option B: GitHub Deploy (für einfachere Updates)**

1. **GitHub Repository erstellen**
   - Gehen Sie zu: https://github.com
   - Klicken Sie "New repository"
   - Name: `paartherapie-website`
   - Visibility: Public (für kostenloses Hosting)

2. **Datei hochladen**
   - Im Repository: "Add file" → "Upload files"
   - Laden Sie `paartherapie_website_seo.html` hoch
   - **Wichtig:** Benennen Sie sie um in `index.html`
   - Commit: "Initial website upload"

3. **Mit Netlify verbinden**
   - In Netlify: "Add new site" → "Import an existing project"
   - Wählen Sie "GitHub"
   - Autorisieren Sie Netlify
   - Wählen Sie Ihr Repository `paartherapie-website`
   - Build settings: (leer lassen - reine HTML-Seite)
   - Klicken Sie "Deploy site"

4. **Vorteil dieser Methode:**
   - Zukünftige Updates: Einfach neue `index.html` auf GitHub hochladen
   - Netlify erkennt Änderungen automatisch und deployt neu

---

## ⚙️ Empfohlene Netlify-Einstellungen

### **1. HTTPS aktivieren (automatisch)**
- Netlify aktiviert automatisch kostenloses SSL (Let's Encrypt)
- Ihre Website wird sicher über HTTPS erreichbar sein

### **2. Custom Domain (wenn gewünscht)**
Empfohlene Subdomain-Optionen:
- `paartherapie.thomaslaggner.at`
- `paartherapie.professionelle-hilfe.com`
- `paar.thomaslaggner.at`

**DNS-Einstellungen bei Ihrem Domain-Provider:**
```
Type: CNAME
Name: paartherapie (oder Ihre gewählte Subdomain)
Value: Ihre-netlify-site.netlify.app
TTL: 3600
```

### **3. Weiterleitungen einrichten (optional)**
Falls Sie möchten, dass mehrere URLs auf die Seite zeigen:

Erstellen Sie eine Datei `_redirects` (ohne Endung) mit folgendem Inhalt:
```
/paartherapie   /   301
/paar          /   301
```

Laden Sie diese zusammen mit der `index.html` hoch.

### **4. Form-Handling (Kontaktformular)**
Falls Sie später ein Kontaktformular hinzufügen:
- Netlify bietet kostenloses Form-Handling
- Einfach `netlify` Attribut zum `<form>`-Tag hinzufügen
- Sie erhalten Benachrichtigungen per E-Mail

---

## 🔍 SEO nach dem Deploy

### **1. Google Search Console einrichten**
- Gehen Sie zu: https://search.google.com/search-console
- Fügen Sie Ihre neue Netlify-URL hinzu
- Verifizieren Sie die Domain
- Reichen Sie die Sitemap ein (Netlify generiert automatisch eine)

### **2. Google My Business aktualisieren**
- Falls Sie ein GMB-Profil haben
- Fügen Sie die neue Paartherapie-URL als "Appointment Link" hinzu

### **3. Backlinks von Hauptseite**
- Fügen Sie auf `www.professionelle-hilfe.com` einen Link zur Paartherapie-Seite hinzu
- Beispiel: "Spezialisiert auf Paartherapie: [Link zur Netlify-Seite]"

---

## 📊 Monitoring & Analytics

### **Google Analytics (optional)**
Falls Sie Besucherstatistiken möchten:

1. Google Analytics Account erstellen
2. Property für Paartherapie-Seite anlegen
3. Tracking-Code erhalten
4. In `index.html` vor `</head>` einfügen:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### **Netlify Analytics**
- Netlify bietet auch eigene Analytics (kostenpflichtig: $9/Monat)
- Vorteil: Server-side Tracking (kein Cookie-Banner nötig)

---

## ✅ Checkliste nach dem Deploy

- [ ] Website ist live und lädt korrekt
- [ ] Alle Links funktionieren (besonders zu www.professionelle-hilfe.com)
- [ ] eTermin-Buchungslink funktioniert
- [ ] ratedo.de Widget wird angezeigt
- [ ] Telefonnummer und E-Mail sind klickbar (mobile Geräte)
- [ ] Website ist auf Smartphone/Tablet getestet
- [ ] HTTPS-Zertifikat ist aktiv (Schloss-Symbol im Browser)
- [ ] Custom Domain verbunden (falls gewünscht)
- [ ] Google Search Console verifiziert
- [ ] Backlink von Hauptseite gesetzt

---

## 🆘 Troubleshooting

### **Problem: "Page not found" nach Deploy**
→ Lösung: Datei muss `index.html` heißen (nicht `paartherapie_website_seo.html`)

### **Problem: ratedo.de Widget lädt nicht**
→ Lösung: Warten Sie 2-3 Minuten nach Deploy (Script braucht Zeit zum Laden)

### **Problem: Styling sieht anders aus**
→ Lösung: Hard Refresh im Browser (Strg+F5 / Cmd+Shift+R)

### **Problem: Custom Domain zeigt Fehler**
→ Lösung: DNS-Propagation kann 24-48h dauern

---

## 💡 Nächste Schritte (optional)

1. **Cookie-Banner hinzufügen** (DSGVO-konform)
2. **Impressum & Datenschutz** als separate Seiten
3. **Kontaktformular** mit Netlify Forms
4. **Blog-Sektion** für Fachartikel
5. **Bildmaterial** für emotionalere Ansprache

---

## 📞 Support

Bei Fragen zum Deployment:
- **Netlify Support:** https://www.netlify.com/support/
- **Netlify Dokumentation:** https://docs.netlify.com

---

**Viel Erfolg mit Ihrer neuen Paartherapie-Website!** 🎉
