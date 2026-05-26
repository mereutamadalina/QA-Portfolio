# 🧪 QA Testing Portfolio — Manual Testing Project

> **Proiect de testare manuală** realizat pentru platformele **Facebook** și **Instagram**, acoperind autentificarea utilizatorilor și funcționalitatea de resetare a parolei.

---

## 📋 Sumar

| Categorie | Fișier | Descriere | Cantitate |
|---|---|---|---|
| ✅ Test Cases | `TestCase.xlsx` | Cazuri de test pentru autentificare | 5 TC |
| 🐛 Bug Reports | `Bug_Report.xlsx` | Rapoarte de defecte la reset parolă | 5 Bug-uri |

---

## 📁 Structura Proiectului

```
qa-testing-portfolio/
├── TestCase.xlsx       # Cazuri de test — Facebook & Instagram Login
├── Bug_Report.xlsx     # Rapoarte de bug-uri — Forgot Password Flow
└── README.md           # Documentație proiect
```

---

## ✅ Test Cases — `TestCase.xlsx`

Cazuri de test scrise pentru funcționalitatea de **autentificare** pe Facebook și Instagram.

### 📊 Rezumat Execuție

| TC ID | Platformă | Descriere | Status | Data |
|---|---|---|---|---|
| `FBTC_01` | 🔵 Facebook | Autentificare cu credențiale valide | ✅ Passed | 01.10.2025 |
| `FBTC_02` | 🔵 Facebook | Autentificare cu parolă greșită | ✅ Passed | 01.10.2025 |
| `FBTC_03` | 🔵 Facebook | Autentificare cu câmpuri goale | ✅ Passed | 01.10.2025 |
| `IGTC_04` | 🟣 Instagram | Autentificare cu credențiale valide | ✅ Passed | 01.10.2025 |
| `IGTC_05` | 🟣 Instagram | Restabilirea parolei prin email | ✅ Passed | 01.10.2025 |

**Rezultat: 5/5 teste trecute cu succes ✅**

### 📝 Structura unui Test Case

Fiecare caz de test conține:
- **ID** — identificator unic (ex: `FBTC_01`)
- **Descrierea** — scopul testului
- **Condiții preliminare** — ce trebuie să existe înainte de test
- **Dependințe** — mediu necesar (browser, conexiune)
- **Pași de execuție** — instrucțiuni detaliate pas cu pas
- **Date de test** — input-uri utilizate
- **Rezultate actuale** — ce s-a întâmplat efectiv
- **Rezultate așteptate** — comportamentul corect așteptat
- **Status** — Passed / Failed
- **Data execuției** & **Executant**

---

## 🐛 Bug Reports — `Bug_Report.xlsx`

Bug-uri identificate în fluxul **Forgot Password** (resetare parolă) testat pe multiple platforme și browsere.

### 🔴 Rezumat Bug-uri

| Bug ID | Mediu | Titlu | Prioritate |
|---|---|---|---|
| `Bug01` | Windows 10 / Chrome 120 | Butonul „Forgot Password" nu este vizibil pe pagina de Login | 🔴 High |
| `Bug02` | Windows 11 / Edge | Mesajul de eroare pentru e-mail invalid nu apare | 🟡 Medium |
| `Bug03` | Android Chrome | Formularul acceptă spații la începutul e-mailului | 🟢 Low |
| `Bug04` | iOS Safari | Codul de verificare expiră prea rapid (< 10 secunde) | 🔴 High |
| `Bug05` | Windows 10 / Chrome | Parola nouă nu se actualizează în sistem după reset | 🔴 High |

### 📊 Distribuție după Prioritate

```
High   ████████████ 3 bug-uri (60%)
Medium ████         1 bug  (20%)
Low    ████         1 bug  (20%)
```

### 📝 Structura unui Bug Report

Fiecare raport de bug conține:
- **ID** — identificator unic (ex: `Bug01`)
- **Titlu** — descriere concisă a problemei
- **Pre-condiții** — starea sistemului înainte de reproducere
- **Prioritate** — High / Medium / Low
- **Pași de reproducere** — cum se reproduce bug-ul
- **Rezultate actuale** — comportamentul greșit observat
- **Rezultate așteptate** — comportamentul corect

---

## 🛠️ Tehnici & Instrumente Folosite

| Categorie | Detalii |
|---|---|
| **Tip de testare** | Testare manuală funcțională |
| **Tehnici de design** | Partiționarea echivalenței, analiza valorilor de limită |
| **Platforme testate** | Facebook Web, Instagram Web & Mobile |
| **Browsere** | Chrome, Edge, Safari (iOS), Chrome (Android) |
| **Documentare** | Microsoft Excel |
| **Acoperire** | Positive testing, Negative testing, Edge cases |

---

## 👩‍💻 Autor

**Madalina Mereuta**  
Manual QA Tester  

---

> *Acest proiect face parte din portofoliul meu de QA și demonstrează capacitatea de a scrie test case-uri clare, detaliate și de a raporta bug-uri în mod profesionist.*
