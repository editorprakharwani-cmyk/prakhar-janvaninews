# प्रखर जनवाणी – वेबसाइट

## Netlify पर अपलोड कैसे करें

1. **पूरा folder** (`prakhar-janvani`) को zip करें
2. [Netlify.com](https://netlify.com) पर जाएं → Free account बनाएं
3. "Sites" → "Add new site" → "Deploy manually" पर क्लिक करें
4. zip file को drag & drop करें
5. कुछ seconds में आपकी वेबसाइट live होगी!

---

## संपादक लॉगिन

- URL: `your-site.netlify.app/admin/login.html`
- Default Username: `editor`
- Default Password: `PrakharJV@2025`

⚠️ **पहले login करके पासवर्ड बदलें!**  
`admin/login.html` file खोलें और `ADMIN_PASS` की value बदलें।

---

## फ़ाइल संरचना

```
prakhar-janvani/
├── index.html          ← होम पेज
├── uttarakhand.html    ← उत्तराखंड समाचार
├── pradeshik.html      ← प्रादेशिक समाचार
├── rashtriya.html      ← राष्ट्रीय/अंतराष्ट्रीय
├── khel.html           ← खेल/मनोरंजन
├── shiksha.html        ← शिक्षा/करियर
├── vigyan.html         ← विज्ञान/नई खोजें
├── contact.html        ← संपर्क पेज
├── article.html        ← समाचार detail page
├── netlify.toml        ← Netlify config
├── css/
│   └── style.css       ← पूरी styling
├── js/
│   └── main.js         ← RSS feeds + JavaScript
└── admin/
    ├── login.html      ← संपादक लॉगिन
    └── panel.html      ← समाचार लिखने का पैनल
```

---

## Google Sheet सेटअप

1. [Google Sheets](https://sheets.google.com) पर नई Sheet बनाएं
2. Sheet का नाम रखें: `PrakharJanvani_News`
3. Admin Panel → Google Sheet section में URL paste करें
4. "सेव करें" दबाएं

---

## RSS Feeds

| सेक्शन | स्रोत | Feed |
|--------|-------|------|
| उत्तराखंड | अमर उजाला | amarujala.com/rss/uttarakhand.xml |
| राष्ट्रीय | DD News | ddnews.gov.in/en/feed/ |
| अन्य | दैनिक भास्कर | bhaskar.com/rss |

---

## RNI जानकारी
- **पंजीकरण:** UAHIN/25/A4742
- **प्रकाशन:** साप्ताहिक (हिंदी)
- **स्थान:** देहरादून, उत्तराखण्ड

© प्रखर जनवाणी हिंदी साप्ताहिक
