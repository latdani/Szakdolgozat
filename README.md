# LiftLog – Edzés- és étkezésnapló webalkalmazás

A **LiftLog** egy magyar nyelvű webalkalmazás, amelyben egy helyen naplózhatók az edzések, az étkezések és a
testsúly, a fejlődés pedig diagramokon követhető. Szakdolgozati projekt (SZTE, programtervező informatikus BSc).

**Élő változat:** https://liftlog-w5a9.onrender.com
(ingyenes tárhely: 15 perc tétlenség után leáll, ezért az első betöltés kb. 50 másodpercig tarthat)

---

## Funkciók

- **Fiók:** regisztráció, bejelentkezés, kijelentkezés (bcrypt jelszó-hash, JWT token)
- **Edzésnapló:** edzés rögzítése izomcsoporttal és tetszőleges számú gyakorlattal (súly, szett, ismétlés);
  előzmények kártyákon, szerkesztés, törlés
- **Étkezésnapló:** étkezések ételekkel, kalóriával és makrotápanyagokkal; félkör alakú kijelző a mai
  kalóriabevitelről a napi célhoz képest; szerkesztés, törlés
- **Profil:** név, cél (izomnövelés / fogyás / szinten tartás), napi kalóriacél, testsúly
- **Testsúly-előzmények:** napi testsúly rögzítése (korábbi napra is), lista a változással, törlés
- **Statisztikák:** heti edzésszám, edzésvolumen, napi kalória a célhoz képest, testsúly alakulása (Chart.js)
- **Kezdőlap:** bejelentkezve saját összesítő (heti edzés, mai kalória, testsúly és 30 napos változás, utolsó edzés)
- **Reszponzív felület:** mobilon hamburger menü; magyar dátum- és számformátum

## Technológiák

| Réteg | Technológia |
|---|---|
| Frontend | Angular 19 (standalone komponensek), TypeScript, RxJS, Chart.js, Font Awesome |
| Backend | Node.js, Express 5, jsonwebtoken, bcryptjs, dotenv |
| Adatbázis | MongoDB Atlas, Mongoose |
| Tesztek | Jest, supertest, mongodb-memory-server (backend); Jasmine, Karma (frontend) |
| Üzemeltetés | Render (egy Web Service szolgálja ki a frontendet és az API-t) |

---

## Telepítés és futtatás helyben

### Előfeltételek

- [Node.js](https://nodejs.org/) 20 LTS vagy újabb (az npm-mel együtt települ)
- Egy MongoDB adatbázis: ingyenes [MongoDB Atlas](https://www.mongodb.com/atlas) fiók vagy helyben futó MongoDB
- Git
- A frontend tesztjeihez Google Chrome

### 1. A forráskód letöltése

```bash
git clone https://github.com/latdani/Szakdolgozat.git
cd Szakdolgozat
```

### 2. A függőségek telepítése

A gyökérmappában egy paranccsal települ a gyökér, a frontend és a backend összes függősége:

```bash
npm run install-all
```

### 3. Környezeti változók beállítása

Másold le a mintát, majd töltsd ki:

```bash
cp backend/.env.example backend/.env
```

| Változó | Jelentés |
|---|---|
| `MONGO_URI` | Az adatbázis kapcsolódási címe. Atlasnál: *Database → Connect → Drivers*, a felhasználónevet és a jelszót helyettesítsd be. Helyi MongoDB-nél pl. `mongodb://127.0.0.1:27017/LiftLogDB` |
| `PORT` | A backend portja (alapból 5000; a frontend proxyja is erre mutat) |
| `JWT_SECRET` | Hosszú, véletlen szöveg a tokenek aláírásához. Generálható így: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |

> A `.env` fájl nem kerül fel a GitHubra (`.gitignore`). Soha ne írd a jelszót a forráskódba.

**Atlas esetén:** a *Security → Network Access* menüben engedélyezd a saját IP-címedet (*Add Current IP Address*),
különben a backend `Could not connect to any servers` hibával nem tud csatlakozni.

### 4. Indítás fejlesztői módban

```bash
npm run dev
```

Ez egyszerre indítja a backendet (http://localhost:5000) és a frontendet (http://localhost:4200). Az alkalmazás a
**http://localhost:4200** címen nyílik meg; a frontend az `/api` kéréseket proxyn keresztül a backendnek küldi.

A backend módosítása után a szervert újra kell indítani (Ctrl+C, majd `npm run dev`).

### 5. Tesztek futtatása

```bash
npm test
```

A backend tesztjei memóriában futó MongoDB-vel dolgoznak, a valódi adatbázist nem érintik; a frontend tesztjei
fej nélküli (headless) Chrome-ban futnak. Csak a backend tesztjei: `npm test --prefix backend`.

### 6. Éles változat helyben

```bash
npm run build
npm start
```

A `build` lefordítja az Angular alkalmazást, a `start` pedig elindítja a backendet, amely ilyenkor a lefordított
frontendet is kiszolgálja: minden a **http://localhost:5000** címen érhető el.

---

## Üzembe helyezés (Render)

Egyetlen Render *Web Service* futtatja a teljes alkalmazást:

| Beállítás | Érték |
|---|---|
| Branch | `main` |
| Build Command | `npm run build` |
| Start Command | `npm start` |
| Környezeti változók | `MONGO_URI`, `JWT_SECRET` |

Atlasnál a Network Access listához a `0.0.0.0/0` címet kell hozzáadni, mert az ingyenes Render szolgáltatás
IP-címe változik. Új verzió élesítése: *Manual Deploy → Deploy latest commit*.

---

## Projektstruktúra

```
├── package.json          közös szkriptek: dev, install-all, test, build, start
├── backend/
│   ├── server.js         Express app, User és Workout modell, hitelesítés, profil és edzés végpontok
│   ├── middleware/auth.js   JWT ellenőrzés
│   ├── models/           Meal, Weight
│   ├── routes/           /api/meals, /api/weights
│   ├── tests/            API tesztek
│   └── .env.example
└── frontend/
    ├── proxy.conf.json
    └── src/app/
        ├── components/   home, login, register, workout-log, meal-log, stats, profile, about
        ├── services/     API szolgáltatások, auth interceptor, AuthGuard
        └── navbar/, footer/
```

## API röviden

A `/api/register` és a `/api/login` kivételével minden végponthoz `Authorization: Bearer <token>` fejléc kell, és
minden művelet a bejelentkezett felhasználó saját adatain fut.

| Metódus | Útvonal | Leírás |
|---|---|---|
| POST | `/api/register`, `/api/login` | Regisztráció, bejelentkezés (tokent ad vissza) |
| GET, PUT | `/api/profile` | Saját profil lekérése, módosítása |
| GET, POST | `/api/workouts` | Edzések listája, új edzés |
| PUT, DELETE | `/api/workouts/:id` | Edzés módosítása, törlése |
| GET, POST | `/api/meals` | Étkezések listája, új étkezés |
| PUT, DELETE | `/api/meals/:id` | Étkezés módosítása, törlése |
| GET, POST | `/api/weights` | Testsúly-előzmények, rögzítés egy napra |
| DELETE | `/api/weights/:id` | Bejegyzés törlése |

## Ágak

- `main` – éles változat (erről települ a Render)
- `develop` – fejlesztési változat

---

**Fejlesztő:** Látkóczki Dániel · Szegedi Tudományegyetem, Informatikai Intézet · 2025–2026
