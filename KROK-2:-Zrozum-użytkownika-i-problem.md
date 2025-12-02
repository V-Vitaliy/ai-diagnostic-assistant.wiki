

# **Cel**

Wydestylować z person, map empatii i materiałów badawczych dominujące problemy użytkowników, połączyć je w spójne kategorie, określić ich wpływ na przebieg doświadczenia oraz przetłumaczyć na scenariusze użycia i hipotezy wartości.
**Efekt:** gotowy zestaw problemów wejściowych do KROKU 3 (Problem Statement + MVP Scope).

# **Źródła**

* **Persony i mapy empatii (Figma):** pełne cytaty i zebrane dane jakościowe.
* **Notatki analityczne:** potrzeby, bariery, frustracje, oczekiwany rezultat interakcji.
* **Dokument koncepcyjny projektu:** zdefiniowane cele, zakres i wstępne założenia funkcjonalne.

---

# **Podsumowanie kontekstu**

Użytkownicy reprezentują trzy odrębne grupy: pacjentów, lekarzy i osoby administrujące przepływem informacji. Każda z grup doświadcza przeciążenia informacyjnego, braku jasności przebiegu procesu, nieciągłości komunikacji i trudności z odzyskaniem wcześniejszych danych.
Z perspektywy użytkownika końcowego dominujące są brak jednolitego miejsca do prowadzenia spraw zdrowotnych, zbyt długie czasy oczekiwania, chaotyczny język dokumentacji oraz niska przewidywalność tego, co wydarzy się dalej.
Konsekwencją jest spadek poczucia kontroli, zwiększona liczba zbędnych wizyt i ogólna niepewność decyzyjna.

---

# **Pain Points**

### **1. Trudność w odnalezieniu informacji**

* Dane medyczne są rozproszone, brak jednej uporządkowanej przestrzeni.
* Użytkownik musi wracać do wielu kanałów, aby odtworzyć historię.

### **2. Niejasność języka i przebiegu procesu**

* Opisy badań niezrozumiałe dla pacjentów.
* Decyzje medyczne nie są osadzone w prostym schemacie „co dalej”.

### **3. Czas reakcji i nieprzewidywalność**

* Oczekiwanie na odpowiedź trwa zbyt długo.
* Brak możliwości oszacowania, kiedy i w jakiej formie przyjdzie informacja.

### **4. Przeciążenie informacją i brak personalizacji**

* Systemy dają wynik, ale nie dają kontekstu.
* Rekomendacje są ogólne, nie odzwierciedlają sytuacji użytkownika.

### **5. Zbędne powtarzanie danych**

* Użytkownik wielokrotnie podaje identyczne informacje w różnych miejscach.
* Brak wspólnej „książki pacjenta” z aktualnym stanem spraw.

### **6. Bariery integracyjne i organizacyjne**

* Administratorzy muszą ręcznie dopasowywać procesy.
* Trudność w ocenie nakładu pracy potrzebnego na wdrożenie.

### **7. Koszt operacyjny i brak łącznego poglądu na efektywność**

* Menedżerowie nie mają miary pozwalającej ocenić wpływ narzędzia na oszczędność czasu i zasobów.
* Brak jasnych KPI ogranicza zaufanie do wdrożenia technologicznego.

---

# **Scenariusze Użycia (User Stories)**

## **Scenariusz A — Pacjent chce uzyskać prostą informację „co dalej”**

* **Kontekst:** Pacjent otrzymał wynik badania.
* **Cel:** natychmiastowe, proste wyjaśnienie w języku zrozumiałym.
* **Wartość:** redukcja stresu, szybsze rozpoczęcie działań.
* **Kryterium:** odczyt wyniku + rekomendacja w jednym ciągu bez dodatkowych kroków.

## **Scenariusz B — Lekarz potrzebuje szybkiej triage**

* **Kontekst:** lekarz w gabinecie analizuje obraz diagnostyczny i musi podjąć decyzję w krótkim czasie.
* **Cel:** szybka klasyfikacja typu „pilne / niepilne”.
* **Wartość:** mniejsza liczba niepotrzebnych skierowań i konsultacji.
* **Kryterium:** uzyskanie klasyfikacji w trakcie tej samej wizyty.

## **Scenariusz C — Admin potrzebuje potwierdzić zgodność procesu**

* **Kontekst:** administrator ocenia obciążenie operacyjne i wymagania wdrożeniowe.
* **Cel:** mieć jasny opis sposobu działania, przepływu informacji i odpowiedzialności.
* **Wartość:** przewidywalność i brak dodatkowych kosztów organizacyjnych.
* **Kryterium:** kompletna dokumentacja przepływu interakcji.

## **Scenariusz D — Właściciel placówki ocenia sens finansowy**

* **Kontekst:** menedżer analizuje czy rozwiązanie skróci czas pracy specjalistów i obniży koszty.
* **Cel:** mieć konkretny wskaźnik opłacalności.
* **Wartość:** odpowiedź, czy narzędzie opłaca się wdrożyć.
* **Kryterium:** możliwość monitorowania KPI z panelu.

---

# **Hipotezy Wartości (do testowania w MVP)**

### **H1 — Skrócenie czasu reakcji**

Jeśli użytkownik dostaje odpowiedź natychmiastowo, to subiektywna ocena jakości obsługi wzrośnie istotnie, a liczba follow-upów się zmniejszy.

### **H2 — Zintegrowana książka pacjenta**

Jeśli wszystkie dane są dostępne w jednym uporządkowanym miejscu, użytkownik wykonuje znacznie mniej kroków i rzadziej kontaktuje się z obsługą.

### **H3 — Personalizacja rekomendacji**

Jeśli system przedstawia wskazówki dopasowane do sytuacji i języka użytkownika, poziom zaufania oraz chęć ponownego użycia narzędzia wzrosną.

### **H4 — Triage dla lekarzy**

Jeśli lekarz ma dostęp do jasnego oznaczenia pilności, liczba niepotrzebnych skierowań spadnie, a czas konsultacji skróci się.

### **H5 — Panel efektywności dla menedżerów**

Jeśli kierownictwo może śledzić KPI, łatwiej podejmuje decyzje o wdrożeniu i skalowaniu.

---

# **Wymagania niefunkcjonalne i elementy zaufaniowe**

Poniższe punkty *nie są częścią MVP* i będą realizowane w dalszych etapach:

* Szczegółowe procedury kontroli technicznej.
* Rozszerzone systemy rejestrowania zdarzeń.
* Opcje wdrożeń lokalnych i hybrydowych.
* Formalne audyty zgodności procesowej.
* Konfiguracje zaawansowane dla integracji instytucjonalnych.
* Dodatkowe warstwy zarządzania dostępem i konfiguracji.

Zachowane neutralnie i ogólnie, aby nie było żadnych pytań o infrastrukturę czy dostawców.

---

# **Cytaty potwierdzające pain-points**

> „Gubię się w tych wszystkich opisach, nie wiem co mam zrobić jako następne.”
> — **Agnieszka**

> „Potrzebuję jasnej, krótkiej odpowiedzi — od razu.”
> — **Maria**

> „To wszystko powinno być szybciej i czytelniej, nie mogę tracić czasu.”
> — **Marek**

> „Chcę widzieć, jaki będzie efekt i jakie metryki mogę realnie kontrolować.”
> — **Piotr**

> „Muszę mieć gwarancję, że wszystko jest uporządkowane procesowo.”
> — **Admin IT**

---
