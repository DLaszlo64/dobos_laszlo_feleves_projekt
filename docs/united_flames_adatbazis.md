# VIZSGAREMEK / PROJEKTDOLGOZAT – ADATBÁZIS TERV

| Dokumentum adatok | Részletek |
| :--- | :--- |
| **Projekt hivatalos címe** | **The United Flame** – E-sport Verseny- és Csapatkezelő Webalkalmazás Backend Rendszerterve és API Dokumentációja |
| **Dokumentum típusa** | Szoftverarchitektúra és Műszaki Rendszerterv (Vizsgaremek Dokumentáció) |
| **Készítő diákok neve** | Dobos László & Szalka László György |
| **Szakma** | 13. évfolyam – Szoftverfejlesztő és -tesztelő technikus |
| **Intézmény címe** | Pestszentlőrinci Technikum (Hengersor) |
| **Konzulens tanár** | Bencze István |
| **Készítés dátuma** | 2026. november 17. |
| **GitHub Repository** | `git@github.com:DLaszlo64/MesterMunka.git` |

---

## 1. Technológiaválasztás indoklása: MySQL

A *The United Flame* rendszeréhez a relációs **MySQL** adatbázis-kezelőt választottuk az alábbi kulcsfontosságú előnyök miatt:

- **ACID elvek (Atomicity, Consistency, Isolation, Durability):** Garancia arra, hogy a tranzakciók (pl. egy csapatba való jelentkezés vagy tagfelvétel) biztonságosan, hibamentesen és teljesen, vagy egyáltalán nem mennek végbe, megőrizve az adatok integritását.
- **Tranzakciókezelés:** Lehetővé teszi az egyidejű műveletek biztonságos kezelését (pl. ha egyszerre többen próbálnak jelentkezni egy utolsó szabad csapathelyre).
- **Komplex relációk hatékony kezelése:** A játékosok, csapatok és edzők közötti sokrétű kapcsolatok könnyen lekérdezhetőek és karbantarthatóak idegen kulcsok (FK) segítségével.

---

## 2. Rendszer áttekintése (A főbb elemek)

A rendszer lényegi részei és azok természetes kapcsolatai:

- **USER (Felhasználó/Játékos):** A platform regisztrált tagjai, akik csapatot vagy játékostársat keresnek.
- **TEAM (Csapat):** A felhasználók által létrehozott e-sport csapatok.
- **GAMES (Játékok):** A támogatott e-sport játékok (pl. CS2, LoL, Valorant), amelyekhez a csapatok és a játékosok kapcsolódnak.
- **COACH (Edző):** Olyan speciális felhasználók, akik csapatokat vagy játékosokat edzenek.
- **TEAM_MEMBERS (Csapattagság):** Kapcsolótábla, amely összeköti a játékosokat a csapatokkal, rögzítve a szerepkörüket és a tagsági viszonyt.

---

## 3. Logikai adatmodell és 3NF normalizáció

Az adatbázis tervezése során a **Harmadik Normálforma (3NF)** elérésére törekedtünk az anomáliák elkerülése érdekében:

- **1NF:** Minden attribútum atomi (pl. a név külön `FIRSTNAME` és `LASTNAME` mezőkre van bontva, nincsenek összetett csoportok).
- **2NF:** Minden nem-kulcs attribútum teljes mértékben a teljes elsődleges kulcstól függ (nincs részleges függőség).
- **3NF:** Nincs tranzitív függőség (nem-kulcs attribútum nem függ másik nem-kulcs attribútumtól). Például a csapatok adatait külön `TEAM` táblába szerveztük, így a csapatnév nem a felhasználótól, hanem kizárólag a csapat azonosítójától függ.

### Relációtípusok:

- **1:N (Egy-a-sokhoz):** Egy csapat (`TEAM`) csak egy konkrét játékhoz (`GAMES`) tartozhat, de egy játékhoz több csapat is kapcsolódhat. (Hasonlóan: egy edzőhöz egy felhasználó tartozik).
- **N:M (Sok-a-sokhoz):** Egy játékos (`USER`) több csapatnak is tagja lehet az idők során, és egy csapat (`TEAM`) is több játékosból áll. Ezt a bonyolult kapcsolatot a **TEAM_MEMBERS** kapcsolótábla segítségével bontottuk fel két darab 1:N kapcsolatra.

---

## 4. Fizikai modell (ERD)

A fizikai megvalósítást az alábbi adatbázis-séma ábrázolja:

![The United Flame ERD](image_6.png)

### Táblák és kényszerek részletesen:

#### 1. USER (Felhasználók)
- `USER_ID` (INT, PK, AUTO_INCREMENT)
- `USERNAME` (VARCHAR(50), UNIQUE, NOT NULL)
- `FIRSTNAME` (VARCHAR(50), NOT NULL)
- `LASTNAME` (VARCHAR(50), NOT NULL)
- `E-MAIL` (VARCHAR(100), UNIQUE, NOT NULL)
- `PHONE` (VARCHAR(20), NULL)
- `COUNTRY` (VARCHAR(50), NOT NULL)
- `PASSWORD` (VARCHAR(255), NOT NULL) — Biztonságos hash tárolására
- `GAME_ID` (INT, FK -> GAMES.GAME_ID, ON DELETE SET NULL)
- `TEAM_ID` (INT, FK -> TEAM.TEAM_ID, ON DELETE SET NULL)

#### 2. TEAM (Csapatok)
- `TEAM_ID` (INT, PK, AUTO_INCREMENT)
- `TEAMNAME` (VARCHAR(100), UNIQUE, NOT NULL)
- `RANK` (VARCHAR(50), NULL)
- `GAME_ID` (INT, FK -> GAMES.GAME_ID, ON DELETE RESTRICT)
- `USER_ID` (INT, FK -> USER.USER_ID, ON DELETE RESTRICT) — Csapatkapitány/Alapító
- `COACH_ID` (INT, FK -> COACH.COACH_ID, ON DELETE SET NULL)

#### 3. GAMES (Játékok)
- `GAME_ID` (INT, PK, AUTO_INCREMENT)
- `GAMENAME` (VARCHAR(100), UNIQUE, NOT NULL)
- `DEVELOPER` (VARCHAR(100), NOT NULL)
- `STYLE` (VARCHAR(50), NOT NULL)

#### 4. COACH (Edzők)
- `COACH_ID` (INT, PK, AUTO_INCREMENT)
- `USER_ID` (INT, FK -> USER.USER_ID, ON DELETE CASCADE)
- `TEAM_ID` (INT, FK -> TEAM.TEAM_ID, ON DELETE SET NULL)
- `GAMER_ID` (VARCHAR(50), NULL)

#### 5. TEAM_MEMBERS (Kapcsolótábla - Csapattagok)
- `TEAM_ID` (INT, FK -> TEAM.TEAM_ID, ON DELETE CASCADE)
- `GAME_ID` (INT, FK -> GAMES.GAME_ID, ON DELETE RESTRICT)
- `USER_ID` (INT, FK -> USER.USER_ID, ON DELETE CASCADE)
- *Összetett Elsődleges Kulcs (PK):* (`TEAM_ID`, `USER_ID`)

---

## 5. Hivatkozás a sémadefinícióra

Az adatbázis létrehozásához szükséges teljes és végleges DDL SQL szkript a projekt gyökérkönyvtárában található meg:  
👉 **[database/schema.sql](../database/schema.sql)**