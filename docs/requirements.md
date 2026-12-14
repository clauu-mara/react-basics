# Cerințe pentru aplicația de învățare React

## 1. Scop

Aplicația este un ghid interactiv de învățare pentru React, destinat inițial unor persoane cu experiență QA — manual și automation — care cunosc C# și puțin Java, dar au experiență limitată sau inexistentă cu JavaScript și React.

Scopul este să învățăm React pas cu pas, prin concepte explicate clar, exemple mici și aplicații practice, astfel încât utilizatorul să poată construi ulterior aplicații React independente.

## 2. Principii pedagogice

1. Experiența web și QA a utilizatorului reprezintă punctul de plecare.
2. JavaScriptul va fi introdus numai pe măsură ce este necesar pentru React.
3. Legăturile cu C# și Java sunt folosite pentru clarificare și nu înlocuiesc explicațiile JavaScript.
4. Fiecare concept va fi explicat înainte de implementare.
5. Codul nu se generează din start; la fiecare etapă vom:
   - identifica obiectivul de învățare;
   - explica termenii și conceptele necesare;
   - compara, când este util, cu C# sau Java;
   - împărți implementarea în pași mici;
   - aplica conceptul împreună;
   - rula și verifica rezultatul;
   - oferi o sarcină practică sau un exercițiu de verificare.
6. Agentul nu va introduce concepte avansate înainte ca fundamentele să fie înțelese.
7. Agentul va explica erorile și soluțiile, nu doar va corecta codul.
8. Convențiile de proiect, regulile de cod și procesele agentului sunt centralizate în `AGENTS.md`.

## 3. Utilizatori și nivel de pornire

### Utilizatori țintă

- QA începători în testarea web;
- QA care fac testare manuală și automation;
- persoane care cunosc C#;
- persoane care au cunoștințe limitate de Java;
- persoane fără experiență practică cu JavaScript și React.

### Experiență presupusă

Utilizatorul poate înțelege concepte generale precum variabile, metode, clase, condiții, colecții și așteptări de testare, dar nu trebuie presupusă familiaritatea cu:

- JavaScript și tipurile sale;
- DOM-ul browserului;
- modulele JavaScript;
- Node.js și npm;
- JSX;
- React, Vite sau alte unelte React;
- asincronismul JavaScript;
- testarea componentelor React.

## 4. Rezultatul urmărit

La final, utilizatorul trebuie să poată:

- explica conceptele fundamentale React;
- explica conceptele JavaScript necesare pentru React;
- crea și organiza componente;
- utiliza props și state;
- trata evenimente;
- afișa liste și condiții;
- utiliza formulare controlate;
- împărți o interfață în componente reutilizabile;
- obține și modifica date prin API-uri;
- gestiona stări de încărcare și erori;
- utiliza React Router pentru navigare;
- gestiona state global sau partajat adecvat;
- folosi hooks și reguli React;
- scrie teste automate pentru comportamentul aplicației;
- construi și rula o aplicație React simplă, completă;
- identifica cauzele unor erori React comune.

## 5. Domeniul aplicației

Aplicația va fi un produs educațional în limba română, cu instrucțiuni tehnice pentru agenți în limba engleză.

Conținutul poate include:

- lecții scurte și ordonate;
- exemple vizuale și explicări pas cu pas;
- exerciții practice;
- provocări bazate pe scenarii QA;
- mini-proiecte;
- verificări de concepte;
- testare manuală și automatizată;
- debugging și inspectarea aplicației;
- progres local al utilizatorului;
- explicații ale terminologiei în limba engleză și română.

Aplicația va păstra o separare clară între explicații, cod și sarcini.

## 6. Structura lecțiilor

Fiecare lecție va folosi, atunci când este relevant, următoarea structură:

1. obiectiv;
2. scenariu sau problemă;
3. termeni noi;
4. explicație progresivă;
5. comparații cu C#, Java sau testarea web;
6. implementare ghidată;
7. verificare în browser;
8. test manual;
9. test automation;
10. recapitulare;
11. exercițiu;
12. criterii de finalizare.

Nu este obligatoriu ca o lecție să fie lungă; este obligatoriu ca fiecare concept să fie introdus clar și verificat practic.

## 7. Curriculum

Curriculumul va fi adăugat și organizat progresiv. Ordinea țintă este:

1. Configurarea mediului și primul proiect React;
2. JavaScript pentru React: valori, variabile, funcții, obiecte, arrays, destructuring, spread, module;
3. JSX și rendering;
4. Componente și organizarea aplicației;
5. Props;
6. State și evenimente;
7. Rendering condițional;
8. Rendering al listelor și chei;
9. Forms și input controlat;
10. Effects și ciclul de viață;
11. Fetch și date asincrone;
12. Custom hooks;
13. Context API;
14. React Router;
15. State management adecvat contextului aplicației;
16. Testare manuală și automatizată;
17. Performanță de bază;
18. Build, deploy și debugging;
19. Mini-aplicații și proiect final.

Ordinea poate fi ajustată numai dacă noile dependențe explicite sunt tratate mai întâi.

## 8. Cerințe funcționale

RF-01: Aplicația trebuie să aibă o structură React rulabilă.

RF-02: Utilizatorul trebuie să poată naviga prin lecții.

RF-03: Lecțiile trebuie să fie organizate în pași și unități ușor de recunoscut.

RF-04: Fiecare lecție trebuie să declare conceptele predate și criteriile de finalizare.

RF-05: Exercițiile trebuie să includă un rezultat așteptat verificabil.

RF-06: Exemplele trebuie să fie mici, izolate și legate de lecția curentă.

RF-07: Aplicația trebuie să includă, acolo unde este relevant, scurtături pentru verificare manuală în browser și pentru automation.

RF-08: Aplicația trebuie să poată crește cu lecții noi fără restructurarea întregului proiect.

RF-09: Termenii noi trebuie să fie explicați înainte să fie folosiți într-un exemplu.

RF-10: Codul nou trebuie să urmeze convențiile din `AGENTS.md`.

RF-11: Aplicarea unui concept nou trebuie să fie făcută pas cu pas în conversația de lucru, nu prin generarea din start a unei aplicații complete.

RF-12: README-ul proiectului trebuie să descrie în limba engleză scopul, răspunsurile, comenziile și modul de lucru.

RF-13: `docs/requirements.md` trebuie să rămână în limba română.

RF-14: `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` și instrucțiunile tehnice trebuie să fie în limba engleză.

RF-15: Toate convențiile agentului trebuie să fie definite exclusiv în `AGENTS.md`; celelalte fișiere de instrucțiuni trebuie să conțină numai referințe către acesta.

## 9. Cerințe tehnice

- Framework-ul principal este React.
- Build tool-ul va fi ales înainte de prima implementare și documentat în `AGENTS.md` dacă devine o convenție.
- JavaScript este limbajul principal, în forma modernă necesară pentru React.
- TypeScript poate fi introdus după stabilirea bazei JavaScript și React, nu la început.
- Proiectul trebuie să fie ușor de rulat local și în VS Code.
- Bibliotecile adăugate trebuie să fie justificate printr-o nevoie didactică sau funcțională clară.
- Dependențele globale inutile trebuie evitate.
- Codul trebuie să fie responsive și accesibil la nivel de bază.
- Soluțiile trebuie să fie explicabile și demonstrabile, nu doar funcționale.

## 10. Cerințe de calitate

CQ-01: O lecție este completă numai dacă utilizatorul poate explica conceptul în cuvinte proprii.

CQ-02: O lecție este completă numai dacă utilizatorul poate aplica conceptul într-un exemplu nou.

CQ-03: Exemplele trebuie să fie verificabile în browser.

CQ-04: Erorile intenționate sau comune trebuie să fie explicate, inclusiv cauza și corectarea.

CQ-05: Interfața trebuie să respecte principiile de bază de accesibilitate: butoane cu nume, etichete pentru formulare, navigare cu tastatură și feedback vizibil.

CQ-06: Instrucțiunile trebuie să prevină ca agentul să sară direct la implementarea completă.

CQ-07: La finalizarea unui pas, agentul trebuie să rezume ce s-a învățat și ce urmează.

CQ-08: Modificările de cod trebuie să fie mici și legate de obiectivul lecției curente.

CQ-09: Testele trebuie să acopere comportamentul nou introdus, nu detalii de implementare arbitrare.

## 11. Criterii de acceptare ale acestui document

Acest document este considerat complet dacă:

- cerințele au fost clarificate fără a solicita implementarea aplicației;
- ținta utilizatorilor este explicită;
- procesul de învățare pas cu pas este obligatoriu;
- curriculumul este definit suficient pentru a permite următoarea etapă;
- convențiile agentului și limba fișierelor sunt definite;
- se păstrează separarea dintre cerințe, instrucțiuni și documentația de proiect;
- cerințele pot fi folosite pentru verificarea instrucțiunilor și a lecțiilor viitoare.
