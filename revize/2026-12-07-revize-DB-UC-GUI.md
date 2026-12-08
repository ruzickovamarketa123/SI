# Revize konzistence návrhu — DB × use cases × GUI

**Datum:** 7. 12. 2026 · **Revidoval:** vyučující · **Rozsah:** ER diagram (DB-01), UC diagramy (UC-01 až UC-04), stavové diagramy (SD-01 až SD-06), GUI wireframy (GUI-01 až GUI-15), komponentový diagram (CMP-01), bezpečnostní analýza (`security/top5hrozeb.csv`), LOINC mapování (`podklady/fhir/mapovani-loinc.csv`).

Celkově je práce na dobré úrovni — diagramy jsou čitelné, značení UML je většinou správné a jednotlivé pohledy na sebe odkazují (GUI uvádí ID use casů, stavové diagramy se propisují do GUI). Problém je v tom, že **návrh databáze nestíhá to, co slibují use casy, stavové diagramy a hlavně GUI**. Níže je seznam konkrétních rozporů. U každého je uvedeno, mezi kterými artefakty rozpor vzniká, proč je to problém a doporučení, jak jej odstranit.

---

## Přehled nálezů

| ID | Závažnost | Artefakty | Nález |
|----|-----------|-----------|-------|
| Z1 | zásadní | DB `threshold` × SD-01, GUI-04, GUI-05 | Tabulka mezí neumí dvě úrovně (žlutá/červená) |
| Z2 | zásadní | DB `patient` × SD-01, GUI-02, GUI-03 | Klinický stav pacienta se nemá kam uložit |
| Z3 | zásadní | DB `alert` × GUI-04 | Chybí sloupec pro výsledek vyhodnocení upozornění |
| Z4 | zásadní | DB `patient` × GUI-03, UC-INT-07, SD-05 | Pacient nemá NIS identifikátor ani NYHA třídu |
| Z5 | zásadní | UC-02 × UC-03, SD-03, GUI-03 | Oprava/zneplatnění měření (UC-API-12) nemá use case na portálu |
| Z6 | zásadní | UC-03, UC-04, GUI-07 | Správa účtů (UC-API-13) nemá aktéra; chybí celý onboarding pacienta |
| S1 | střední | DB `audit_log` × REQ-01, GUI-05 | Auditní log nemá `new_value` ani důvod změny |
| S2 | střední | DB `patient` × SD-05 | Synchronizační stav demografických dat pacienta nelze uložit |
| S3 | střední | GUI-03 × UC-02, UC-03 | Záložka „Auditní stopa" nemá žádný use case |
| S4 | střední | DB `device` × GUI-11, REQ-04 | Zařízení nemá stav, certifikát ani whitelist modelů; chybí UC párování |
| S5 | střední | DB `push_registration` × UC-01, UC-03 | Push notifikace nemají jediný use case |
| D1–D6 | drobné | viz níže | Dílčí nesrovnalosti v GUI a požadavcích |

---

## Zásadní nálezy

### Z1 — Tabulka `threshold` neumí dvě úrovně mezí

**Rozpor:** Celý koncept varování stojí na dvou úrovních — SD-01 má přechody „splněna žlutá podmínka" a „splněna červená podmínka", GUI-04 pracuje se žlutými a červenými upozorněními a GUI-05 má pro každý parametr čtyři vstupy: *Žlutá min, Žlutá max, Červená min, Červená max*. Tabulka `threshold` má ale jen jedno `min_value`/`max_value` a **žádný sloupec rozlišující úroveň**.

**Proč je to problém:** Formulář z GUI-05 nelze do této tabulky uložit. Ani řešení „dva řádky na parametr" nefunguje, protože podle ničeho nepoznáte, který řádek je žlutá a který červená mez.

**Doporučení:** Přidat do `threshold` sloupec `level enum('yellow','red')`, případně rozšířit řádek na čtyři sloupce (`yellow_min`, `yellow_max`, `red_min`, `red_max`). První varianta je čistší a odpovídá i úrovni v tabulce `alert`.

### Z2 — Klinický stav pacienta není nikde uložen

**Rozpor:** SD-01 definuje stavový automat klinického stavu pacienta (*Stabilní stav → Možné zhoršení → Závažné zhoršení → Po posouzení lékařem*). GUI-02 podle tohoto stavu řadí a filtruje seznam pacientů (dlaždice „Závažné zhoršení / Možné zhoršení / Stabilní") a GUI-03 zobrazuje badge „stav: závažné". V tabulce `patient` ale **žádný sloupec stavu není**.

**Proč je to problém:** Stavový diagram popisuje stav, který systém nikde neudržuje. Seznam pacientů podle rizika (hlavní obrazovka lékaře!) by se musel při každém zobrazení dopočítávat z otevřených upozornění, což je nepraktické a v návrhu to není nikde popsáno.

**Doporučení:** Přidat `patient.clinical_state enum` (+ případně `state_changed_at`), aktualizovaný při vytvoření/vyhodnocení upozornění přesně podle přechodů v SD-01.

### Z3 — Chybí výsledek vyhodnocení upozornění

**Rozpor:** GUI-04 obsahuje povinný výběr „Výsledek ▾ (kontaktován / úprava léčby / hospitalizace / chyba měření)" + poznámku. Tabulka `alert` má `status` (životní cyklus dle SD-04: nové/zobrazeno/eskalováno/vyhodnoceno), `note`, `evaluated_by`, `evaluated_at` — ale **žádný sloupec pro výsledek vyhodnocení**.

**Proč je to problém:** `status` nelze zneužít pro výsledek — drží životní cyklus ze SD-04. Výsledek „chyba měření" je navíc klinicky důležitý údaj (navazuje na zneplatnění měření, Z5), nelze ho schovat do volného textu poznámky.

**Doporučení:** Přidat `alert.result enum('contacted','therapy_adjusted','hospitalized','measurement_error')`.

### Z4 — `patient` nemá NIS identifikátor ani NYHA klasifikaci

**Rozpor:** Hlavička detailu pacienta (GUI-03) zobrazuje „věk · NYHA · RČ · **NIS ID**". UC-INT-07 („Ověřit pacienta v NIS") a SD-05 (větev „pacient v NIS neexistuje") s identifikací pacienta v NIS pracují. V ER diagramu má ale `nis_identifier` pouze tabulka `doctor`; `patient` má jen `national_id`.

**Proč je to problém:** Integrátor nemá podle čeho pacienta v NIS spárovat (RČ může posloužit jako fallback, ale GUI zobrazuje RČ a NIS ID jako dva různé údaje). NYHA třída se nemá kam uložit vůbec — a u systému pro srdeční selhání je to základní klinický atribut.

**Doporučení:** Přidat `patient.nis_identifier` a `patient.nyha_class enum('I','II','III','IV')`.

### Z5 — Oprava/zneplatnění měření chybí v use casech portálu

**Rozpor:** UC-API-12 („Opravit nebo zneplatnit měření") existuje v API, SD-03 má přechody „lékař opravil hodnotu" a „lékař zneplatnil" a GUI-03 se na UC-API-12 přímo odkazuje (sloupec Akce u posledních měření). V UC diagramu webového portálu (UC-02) ale **use case pro lékaře chybí** — lékař tam má jen UC-WEB-06 až 09.

**Proč je to problém:** Typická díra mezi vrstvami: API a GUI funkci mají, ale v use casech portálu, které definují, co lékař smí dělat, není. Funkční požadavky se odvozují právě z UC diagramů — takto by se funkce při implementaci portálu ztratila.

**Doporučení:** Doplnit do UC-02 use case „UC-WEB-10 Opravit nebo zneplatnit měření" (aktér Lékař), navázaný na UC-API-12.

### Z6 — Správa účtů visí ve vzduchu, chybí onboarding pacienta

**Rozpor:** UC-API-13 („Spravovat uživatelské účty") volá podle UC-03 webový portál, ale v UC-02 (portál) žádný use case správy účtů není a aktér Administrátor v portálu vůbec nevystupuje. GUI-07 (administrace integrátoru) má v menu položku „Uživatelské účty", ale UC-04 (integrátor) nic takového neobsahuje — a podle CMP-01 integrátor s WEB API vůbec nekomunikuje (jde přímo do DB).

**Proč je to problém:** Nikde v návrhu není popsáno, **kdo a jak založí pacienta**: vytvoření účtu, přiřazení k lékaři (`patient.doctor_id`), zaznamenání souhlasu (`patient.consent_at`), registrace zařízení. Bez onboardingu systém nemůže začít fungovat — DB s těmito sloupci počítá, ale žádný proces je nenaplní.

**Doporučení:** Rozhodnout, kde administrace žije (nejspíš samostatná sekce portálu s aktérem Administrátor), doplnit use casy „Založit pacienta", „Přiřadit lékaře", „Zaznamenat souhlas" a sladit GUI-07 s UC-04 (buď položku „Uživatelské účty" z GUI integrátoru odstranit, nebo ji v UC doplnit).

---

## Střední nálezy

### S1 — `audit_log` nemá `new_value` ani důvod změny

Vlastní bezpečnostní požadavek REQ-01 (`top5hrozeb.csv`) říká: *„Každá změna záznamu vytvoří auditní záznam (kdo, kdy, **stará a nová hodnota**)"* — tabulka má ale jen `old_value`. GUI-05 navíc ukládá „Důvod změny (do auditní stopy)", pro který žádný sloupec neexistuje. **Doporučení:** přidat `new_value json` a `reason text`. Pěkný příklad, jak si bezpečnostní analýza a DB návrh nerozumí uvnitř jedné práce.

### S2 — Synchronizační stav demografických dat pacienta

SD-05 (synchronizace pacienta) má přechod „data pacienta změněna" → stav *Čeká* („entry / stav = čeká"). Sloupce `sync_status`/`sync_attempts` mají jen `measurement` a `questionnaire_response`; u `patient` není kam stav z SD-05 zapsat. **Doporučení:** buď přidat sync sloupce i do `patient`, nebo v SD-05 upřesnit, že se synchronizují pouze měření a dotazníky.

### S3 — Záložka „Auditní stopa" v GUI-03 nemá use case

GUI-03 nabízí lékaři záložku „Auditní stopa", ale žádný use case portálu ani API (UC-02, UC-03) čtení auditního logu neposkytuje. Zobrazování auditní stopy navíc vyžaduje rozmyslet oprávnění (kdo smí číst čí audit). **Doporučení:** doplnit UC „Zobrazit auditní stopu pacienta" + odpovídající API use case, nebo záložku z GUI odstranit.

### S4 — `device`: párování, stav a schválené modely

GUI-11 zobrazuje u zařízení stav („připojeno"), „poslední data [čas]" a poznámku „Přijímají se jen schválené modely zařízení"; REQ-04 požaduje seznam schválených zařízení, párování s pacientem a certifikát zařízení. Tabulka `device` má jen typ/výrobce/model/sériové číslo — **chybí stav, čas párování, certifikát i vazba na číselník schválených modelů**. V UC-01 zároveň není use case pro přidání/odebrání zařízení pacientem (UC-APP-07 „Navázat spojení" je komunikace aplikace se senzorem, ne správa párování). **Doporučení:** rozšířit `device` (`status`, `paired_at`, `certificate`), zvážit tabulku `approved_device_model` a doplnit UC „Spravovat spárovaná zařízení".

### S5 — Push notifikace bez use case

Tabulka `push_registration` existuje a CMP-01 obsahuje Push službu (APNs/FCM), ale žádný use case push notifikace neregistruje ani neodesílá — SD-04 eskaluje pouze e-mailem lékaři a GUI-09 červené upozornění pacientovi jen zobrazuje. **Doporučení:** doplnit use casy „Registrovat zařízení pro push" (aplikace) a „Odeslat push notifikaci" (API, např. při červeném upozornění pacientovi), nebo tabulku i komponentu z návrhu vypustit.

---

## Drobné nálezy

- **D1 — Úroveň „info" (GUI-14):** aplikace zobrazuje upozornění s úrovní „info", ale SD-01/SD-04 i GUI-05 znají jen žlutou a červenou. Sjednotit výčet úrovní. Totéž GUI-14 „Doporučení: [text]" — zobrazuje se i u stavu „nové", takže nejde o poznámku lékaře (`alert.note`); pro doporučení pacientovi není v `alert` sloupec (nabízí se generovat ho z pravidla, pak to ale popište).
- **D2 — Výchozí meze pracoviště (GUI-05):** sloupec „Výchozí pracoviště" a tlačítko „Obnovit výchozí" předpokládají uložené výchozí meze, ale `threshold` je vázán na konkrétního pacienta (`patient_id`). Chybí tabulka/řádky výchozích mezí.
- **D3 — Historie dotazníků (GUI-06):** tabulka má sloupec „Stav", ale `questionnaire_response` žádný stavový sloupec nemá (jen `sync_status`); naopak odpověď `extra_pillows` v GUI chybí mezi sloupci.
- **D4 — Výpadek NIS (GUI-07, SD-06):** „Výpadek od [hodnota]" a akce „uložit začátek výpadku" nemají v DB místo (v `integrator_settings` ani jinde); „Testovací e-mail" v GUI-07 nemá use case.
- **D5 — „Dnešní plán" (GUI-09):** blok denního plánu pacienta nemá entitu v DB ani use case (kdo plán definuje?).
- **D6 — Přihlašování vs. DB (REQ-02, GUI-01):** blokace po 5 neúspěšných pokusech vyžaduje čítač pokusů, který v `user` není; pro FIDO2 klíče a vazbu na NIA nestačí jediné pole `mfa_secret` (TOTP). Zvážit tabulku `user_credential`.

---

## Co je naopak konzistentní (a stojí za pochvalu)

- **`alert` × SD-04:** sloupce `viewed_at`, `evaluated_by`, `evaluated_at`, `deadline`, `note` přesně pokrývají stavy a akce diagramu upozornění včetně eskalace; `doctor.notification_email` podporuje eskalační e-maily.
- **`integrator_settings` × UC-04 × SD-06:** `period_minutes`, `max_retries`, `outage_threshold_min` i `notification_emails` odpovídají use casům UC-INT-01/02 a prahu výpadku v SD-06 (včetně výchozích 4 h).
- **Krevní tlak přes `value`/`value_2`** odpovídá LOINC mapování (systola/diastola jako komponenty panelu 85354-9).
- **Offline fronta v aplikaci (SD-03, GUI-15)** je důsledně klientská záležitost a správně se nepromítá do serverové DB; idempotence („ID už existuje → potvrdit bez uložení") je v SD-03 pěkně podchycena.
- GUI wireframy důsledně odkazují na ID use casů a stavových diagramů — výborný návyk, právě díky němu se rozpory dobře dohledávají.

---

## Shrnutí pro tým

Nejdůležitější k opravě před finálem dokumentu (10. 12.): **Z1** (úrovně mezí), **Z2** (klinický stav pacienta) a **Z6** (onboarding) — to jsou věci, bez kterých návrh nefunguje jako celek. Z5, Z3 a Z4 jsou rychlé opravy (jeden use case, dva sloupce). Střední a drobné nálezy zvažte podle času; minimálně je zmiňte v dokumentu jako známá omezení.
