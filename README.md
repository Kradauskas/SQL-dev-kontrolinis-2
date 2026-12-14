# Normalizavimas 1NF–3NF ir Oracle SQL konspektas

## Teorija trumpai

Normalizavimas skaido lentelę į kelias, kad kiekvienas faktas būtų saugomas tik vieną kartą.

| Sąvoka | Reikšmė | Pavyzdys |
| --- | --- | --- |
| PK (pirminis raktas) | Stulpelis, kurio reikšmė niekada nesikartoja ir nurodo vieną eilutę | Orders.OrderID |
| Sudėtinis PK | Keli stulpeliai kartu; kiekvienas atskirai kartojasi, bet jų pora unikali | (Student\_ID, Subject\_ID) |
| FK (išorinis raktas) | Stulpelis, rodantis į kitos lentelės PK; gali kartotis | Orders.CustomerID → Customers |
| A → B | Žinant A, tiksliai žinai B | CustomerID → CustomerFirstName |
| Dalinė priklausomybė | Stulpelis priklauso tik nuo dalies sudėtinio PK | Student\_ID → Student |
| Tranzityvi priklausomybė | PK → X → Y: Y priklauso nuo rakto per tarpininką X | OrderID → CustomerID → vardas |

| Forma | Taisyklė | Kaip taisyti |
| --- | --- | --- |
| 1NF | Kiekviename langelyje viena atominė reikšmė; jokių pasikartojančių grupių (sąrašų, stulpelių X1, X2, X3) | Sąrašą iškelti į atskirą lentelę: viena reikšmė = viena eilutė |
| 2NF | 1NF + jokių dalinių priklausomybių (aktualu tik su sudėtiniu PK) | Kiekvieną rakto dalį su jos stulpeliais iškelti į atskirą lentelę |
| 3NF | 2NF + jokių tranzityvių priklausomybių (ne rakto stulpelis nepriklauso nuo kito ne rakto stulpelio) | Tarpininką ir jo stulpelius iškelti; tarpininkas lieka kaip FK |

FK vieta: klausk „kiek ko?“. FK dedamas į „daug“ pusę, t.y. į lentelę, kurios eilutė turi vieną kitos lentelės įrašą (studentas turi vieną grupę → FK lentelėje Students).

## Algoritmas bet kuriai užduočiai

1. Nustatyk, ką aprašo viena eilutė (užsakymą, studento ir dalyko porą...).
2. Rask PK: stulpelį ar jų derinį, kurio reikšmės nesikartoja.
3. 1NF: ar yra langelių su keliomis reikšmėmis („A, B“) ar stulpelių X1, X2? Jei taip, iškelk juos į atskirą lentelę (PK = tėvinis ID + reikšmė).
4. Užrašyk visas priklausomybes A → B.
5. 2NF: jei PK sudėtinis, ar kuris nors stulpelis priklauso tik nuo vienos rakto dalies? Jei taip, iškelk tą dalį su jos stulpeliais.
6. 3NF: ar yra grandinė PK → X → Y? Jei taip, iškelk X su Y į naują lentelę (X joje PK), o senoje palik X kaip FK.
7. Kiekvienai lentelei pažymėk PK ir FK → kur rodo.
8. Oracle: kurk tėvines lenteles pirmas, tada tas, kurios turi FK. Įterpk duomenis ta pačia tvarka. Patikrink su JOIN.

## 1NF užduotis (Orders su Products)

Lentelė pažeidžia 1NF dviem būdais:

1. **Reikšmės neatominės.** Products, Quantities ir PhoneNumbers langeliuose laikomos kelios reikšmės („Kompiuteris, Pelė“, „1, 2“). Pagal ją negalima patikimai ieškoti, skaičiuoti ar dėti FK.
2. **Pasikartojančios grupės.** Products ir Quantities susieti tik pozicija (pirmas produktas ↔ pirmas kiekis). Pakeitus tvarką viename stulpelyje, duomenys tampa klaidingi.

Sprendimas: kiekvienas sąrašas iškeliamas į atskirą lentelę, kur viena reikšmė yra viena eilutė.

- `Orders(OrderID PK, CustomerName, OrderDate)`
- `OrderItems(OrderID FK→Orders, Product, Quantity)`, PK = (OrderID, Product)
- `OrderPhones(OrderID FK→Orders, PhoneNumber)`, PK = (OrderID, PhoneNumber)

| OrderID | Product |
| --- | --- |
| 101 | Kompiuteris |
| 101 | Pelė |
| 102 | Monitorius |
| 103 | Klaviatūra |
| 103 | Kilimėlis |
| 103 | Pelė |

Quantity ir PhoneNumber reikšmes perkelk iš užduoties ta pačia tvarka (pvz. 101: Kompiuteris = 1, Pelė = 2).

## 2NF užduotis (Student / Subject)

Sudėtinis PK yra (Student\_ID, Subject\_ID). Nei Student\_ID, nei Subject\_ID atskirai eilutės nenusako, nes jų reikšmės kartojasi (S001, C01), bet pora visose eilutėse unikali.

| Stulpelis | Priklauso nuo | Tipas |
| --- | --- | --- |
| Student | tik Student\_ID | dalinė |
| Subject | tik Subject\_ID | dalinė |
| Dėstytojas ir kiti dalyko duomenys (jei yra) | tik Subject\_ID | dalinė |
| Pažymys ar kitas duomuo apie studento ir dalyko porą (jei yra) | viso PK | visiška |

Jei lentelėje nėra stulpelio, priklausančio nuo abiejų ID, rašyk: „Stulpelių, kurie visiškai priklauso nuo viso sudėtinio rakto, nėra.“

Sprendimas:

- `Students(Student_ID PK, Student)`
- `Subjects(Subject_ID PK, Subject, …kiti dalyko stulpeliai)`
- `Enrollments(Student_ID FK→Students, Subject_ID FK→Subjects, …visiškai priklausantys stulpeliai)`, PK = (Student\_ID, Subject\_ID)

Enrollments stulpeliai vienu metu yra ir PK dalis, ir FK. Ryšio lentelėms tai įprasta.

## 3NF užduotis (Orders su Customer)

PK = OrderID. Lentelė yra 2NF (PK vienas, todėl dalinių priklausomybių nėra), bet pažeidžia 3NF dėl tranzityvios priklausomybės:

- OrderID → CustomerID → CustomerFirstName
- OrderID → CustomerID → CustomerLastName

Tarpininkas yra CustomerID. Kliento vardas ir pavardė kartojasi kiekviename jo užsakyme (101 Jonas Jonaitis eilutėse 1 ir 3).

Sprendimas:

- `Customers(CustomerID PK, CustomerFirstName, CustomerLastName)`
- `Orders(OrderID PK, CustomerID FK→Customers, …kiti užsakymo stulpeliai)`

| CustomerID | CustomerFirstName | CustomerLastName |
| --- | --- | --- |
| 101 | Jonas | Jonaitis |
| 102 | Ona | Onaite |

| OrderID | CustomerID |
| --- | --- |
| 1 | 101 |
| 2 | 102 |
| 3 | 101 |

Jei Excel faile (Normalizavimas\_3NF.xlsx) yra daugiau stulpelių, kiekvienam paklausk: ar jis priklauso nuo užsakymo (lieka Orders), ar nuo kliento (į Customers), ar nuo kito ne rakto stulpelio (nauja lentelė).

## Oracle SQL šablonai

SQL Developer: kodą rašyk į Worksheet ir paleisk viską su **Run Script (F5)**. Ctrl+Enter vykdo tik vieną sakinį. Lentelės su FK kuriamos po tėvinių, o trinamos atvirkščia tvarka.

Tipai: `NUMBER` skaičiams ir ID, `VARCHAR2(n)` tekstui, `DATE` datoms.

### Bendri šablonai

```sql
-- Lentelė su paprastu PK
CREATE TABLE Tevine (
    TevinisID  NUMBER,
    Pavadinimas VARCHAR2(50),
    CONSTRAINT pk_tevine PRIMARY KEY (TevinisID)
);

-- Lentelė su FK
CREATE TABLE Vaikine (
    VaikinisID NUMBER,
    TevinisID  NUMBER,
    CONSTRAINT pk_vaikine PRIMARY KEY (VaikinisID),
    CONSTRAINT fk_vaikine_tevine FOREIGN KEY (TevinisID)
        REFERENCES Tevine (TevinisID)
);

-- Ryšio lentelė su sudėtiniu PK ir dviem FK
CREATE TABLE Rysys (
    A_ID NUMBER,
    B_ID NUMBER,
    CONSTRAINT pk_rysys PRIMARY KEY (A_ID, B_ID),
    CONSTRAINT fk_rysys_a FOREIGN KEY (A_ID) REFERENCES A (A_ID),
    CONSTRAINT fk_rysys_b FOREIGN KEY (B_ID) REFERENCES B (B_ID)
);

INSERT INTO Tevine (TevinisID, Pavadinimas) VALUES (1, 'Tekstas');
INSERT INTO Lentele (Data) VALUES (DATE '2024-03-01');
COMMIT;

DROP TABLE Vaikine CASCADE CONSTRAINTS;
```

### 1NF sprendimas

```sql
CREATE TABLE Orders (
    OrderID      NUMBER,
    CustomerName VARCHAR2(50),
    OrderDate    DATE,
    CONSTRAINT pk_orders PRIMARY KEY (OrderID)
);

CREATE TABLE OrderItems (
    OrderID  NUMBER,
    Product  VARCHAR2(50),
    Quantity NUMBER,
    CONSTRAINT pk_orderitems PRIMARY KEY (OrderID, Product),
    CONSTRAINT fk_orderitems_orders FOREIGN KEY (OrderID)
        REFERENCES Orders (OrderID)
);

INSERT INTO Orders VALUES (101, 'Jonaitis Jonas', DATE '2024-03-01');
INSERT INTO Orders VALUES (102, 'Petrauskienė A.', DATE '2024-03-02');
INSERT INTO Orders VALUES (103, 'Kazlauskas P.', DATE '2024-03-02');

INSERT INTO OrderItems VALUES (101, 'Kompiuteris', 1);
INSERT INTO OrderItems VALUES (101, 'Pelė', 2);
-- toliau 102 ir 103 produktai pagal užduotį
COMMIT;
```

### 2NF sprendimas

```sql
CREATE TABLE Students (
    Student_ID VARCHAR2(10),
    Student    VARCHAR2(50),
    CONSTRAINT pk_students PRIMARY KEY (Student_ID)
);

CREATE TABLE Subjects (
    Subject_ID VARCHAR2(10),
    Subject    VARCHAR2(50),
    CONSTRAINT pk_subjects PRIMARY KEY (Subject_ID)
);

CREATE TABLE Enrollments (
    Student_ID VARCHAR2(10),
    Subject_ID VARCHAR2(10),
    CONSTRAINT pk_enrollments PRIMARY KEY (Student_ID, Subject_ID),
    CONSTRAINT fk_enr_students FOREIGN KEY (Student_ID)
        REFERENCES Students (Student_ID),
    CONSTRAINT fk_enr_subjects FOREIGN KEY (Subject_ID)
        REFERENCES Subjects (Subject_ID)
);

INSERT INTO Students VALUES ('S001', 'Anna Gray');
INSERT INTO Students VALUES ('S002', 'Mark Lee');
INSERT INTO Students VALUES ('S003', 'Sarah Kim');
INSERT INTO Subjects VALUES ('C01', 'Duomenų bazės');
INSERT INTO Subjects VALUES ('C02', 'Kompiuterių tinklai');
INSERT INTO Subjects VALUES ('C03', 'Programavimas');
INSERT INTO Enrollments VALUES ('S001', 'C01');
INSERT INTO Enrollments VALUES ('S001', 'C02');
INSERT INTO Enrollments VALUES ('S002', 'C01');
INSERT INTO Enrollments VALUES ('S003', 'C03');
COMMIT;

-- Patikra: atkuria pradinę lentelę
SELECT e.Student_ID, st.Student, e.Subject_ID, su.Subject
FROM Enrollments e
JOIN Students st ON st.Student_ID = e.Student_ID
JOIN Subjects su ON su.Subject_ID = e.Subject_ID;
```

### 3NF sprendimas

```sql
CREATE TABLE Customers (
    CustomerID        NUMBER,
    CustomerFirstName VARCHAR2(30),
    CustomerLastName  VARCHAR2(30),
    CONSTRAINT pk_customers PRIMARY KEY (CustomerID)
);

CREATE TABLE Orders3 (
    OrderID    NUMBER,
    CustomerID NUMBER,
    CONSTRAINT pk_orders3 PRIMARY KEY (OrderID),
    CONSTRAINT fk_orders3_customers FOREIGN KEY (CustomerID)
        REFERENCES Customers (CustomerID)
);

INSERT INTO Customers VALUES (101, 'Jonas', 'Jonaitis');
INSERT INTO Customers VALUES (102, 'Ona', 'Onaite');
INSERT INTO Orders3 VALUES (1, 101);
INSERT INTO Orders3 VALUES (2, 102);
INSERT INTO Orders3 VALUES (3, 101);
COMMIT;

SELECT o.OrderID, o.CustomerID, c.CustomerFirstName, c.CustomerLastName
FROM Orders3 o
JOIN Customers c ON c.CustomerID = o.CustomerID
ORDER BY o.OrderID;
```

Orders3 pavadintas taip, kad nesikirstų su 1NF lentele Orders toje pačioje schemoje. Jei sprendžiate atskirai, vadinkite Orders.

## Oracle: FK, INSERT ir patikra

### FOREIGN KEY

FK susieja stulpelį su kitos lentelės PK. Oracle neleis įrašyti reikšmės, kurios tėvinėje lentelėje nėra, ir neleis ištrinti tėvinės eilutės, į kurią kas nors rodo.

```sql
CONSTRAINT fk_<lentele>_<tevine> FOREIGN KEY (<stulpelis>)
    REFERENCES <TevineLentele> (<jos PK stulpelis>)
```

- FK stulpelio tipas turi sutapti su PK tipu (NUMBER ↔ NUMBER, VARCHAR2 ↔ VARCHAR2).
- REFERENCES lentelė jau turi egzistuoti, todėl tėvines lenteles kurk pirmas.
- Vienoje lentelėje gali būti keli FK: kiekvienas rašomas atskiru CONSTRAINT.
- Stulpelis gali būti ir PK dalis, ir FK (ryšio lentelėse).

### INSERT, DATE ir COMMIT

```sql
-- Su stulpelių sąrašu (saugiau)
INSERT INTO Customers (CustomerID, CustomerFirstName, CustomerLastName)
VALUES (101, 'Jonas', 'Jonaitis');

-- Be sąrašo: reikšmės tiksliai ta tvarka, kaip CREATE TABLE
INSERT INTO Customers VALUES (102, 'Ona', 'Onaite');

-- Data
INSERT INTO Orders VALUES (101, 'Jonaitis Jonas', DATE '2024-03-01');

COMMIT;   -- išsaugo pakeitimus visam laikui
ROLLBACK; -- atšaukia nepatvirtintus pakeitimus
```

- Tekstas rašomas viengubose kabutėse: `'Jonas'`. Skaičiai be kabučių.
- Data: `DATE 'YYYY-MM-DD'` arba `TO_DATE('01.03.2024', 'DD.MM.YYYY')`.
- Įterpimo tvarka tokia pati kaip kūrimo: pirma tėvinės lentelės, tada su FK.
- Be COMMIT kiti seansai duomenų nemato, o uždarius SQL Developer jie gali dingti.

### Patikra su JOIN

JOIN sujungia lenteles atgal per FK = PK. Jei normalizavai teisingai, rezultatas sutampa su pradine lentele, tik be dubliavimo saugykloje.

```sql
-- Dvi lentelės
SELECT v.*, t.<stulpelis>
FROM <Vaikine> v
JOIN <Tevine> t ON t.<PK> = v.<FK>;

-- Trys lentelės (ryšio lentelė viduryje)
SELECT r.A_ID, a.<A stulpelis>, r.B_ID, b.<B stulpelis>
FROM <Rysys> r
JOIN <A> a ON a.A_ID = r.A_ID
JOIN <B> b ON b.B_ID = r.B_ID;

-- Turinio peržiūra
SELECT * FROM <Lentele>;
```

- `v`, `t`, `r` yra trumpiniai (alias), kad nereikėtų kartoti pilno pavadinimo.
- Kiekvienam FK reikia vieno JOIN su viena ON sąlyga.
- Eilučių skaičius po JOIN turi sutapti su pradinės lentelės eilučių skaičiumi.

## Dažnos klaidos

| Klaida | Priežastis | Taisymas |
| --- | --- | --- |
| ORA-00907: missing right parenthesis | Dažniausiai trūksta kablelio tarp stulpelių | Patikrink kiekvienos eilutės galą |
| ORA-00942: table or view does not exist | FK rodo į dar nesukurtą lentelę | Pirma kurk tėvinę lentelę |
| ORA-00955: name is already used | Lentelė jau sukurta | DROP TABLE … CASCADE CONSTRAINTS; ir kurk iš naujo |
| ORA-00001: unique constraint violated | Įterpiama pasikartojanti PK reikšmė | Patikrink, ar ID ar pora unikalūs |
| ORA-02291: parent key not found | FK reikšmės nėra tėvinėje lentelėje | Pirma įterpk tėvinę eilutę |
| ORA-01861: literal does not match format | Data parašyta kaip paprastas tekstas | Naudok DATE '2024-03-01' |
| FK ne toje lentelėje | Apverstas santykis „vienas–daug“ | FK dedamas į „daug“ pusę |
| PK pažymėtas kaip FK | Supainiotos sąvokos | PK yra šios lentelės ID, FK yra nuoroda į kitą |
| Duomenys dingsta po uždarymo | Nepadarytas COMMIT | Po INSERT rašyk COMMIT; |
