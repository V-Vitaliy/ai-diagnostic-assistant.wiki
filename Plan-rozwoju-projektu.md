# Plan Rozwoju Biznesowego i Strategicznego

**Wersja:** 1.0 (Draft Strategiczny)  
**Status:** Planowanie Rynkowe  
<img width=100% height=50% alt="Tabela Business Model Canvas dla projektu AI Diagnostic Assistant" src="https://github.com/user-attachments/assets/4651a4a5-2763-47e9-b845-f8e57593c8fb" />
---

## 1. Strategia Biznesowa (Business Strategy)

### Model Biznesowy
**B2B SaaS (Software as a Service)**  

Produkt nie jest kierowany bezpośrednio do pacjentów (brak B2C) ze względu na:
- bariery prawne,
- brak dostępu pacjentów do surowych danych medycznych (DICOM/RTG).

**Klient docelowy:** placówki medyczne (kliniki, szpitale, centra diagnostyczne).

---

### Propozycja Wartości (Value Proposition)

- **Dla Kliniki**
  - Zwiększenie przepustowości gabinetów o ~30%
  - Skrócenie czasu opisu badań

- **Dla Lekarza**
  - „Druga para oczu” (redukcja błędów diagnostycznych)
  - Automatyzacja tworzenia opisów badań

- **Dla Pacjenta**
  - Krótszy czas oczekiwania na wynik
  - Zrozumiałe wyjaśnienie diagnozy (LLM)

---

### Strumienie Przychodów (Revenue Streams)

- **Abonament miesięczny (Per-Seat)**  
  Opłata za konto lekarza

- **Model wolumenowy (Usage-Based)**  
  Opłata za liczbę analiz powyżej ustalonego limitu

- **Wdrożenia On-Premise**  
  Jednorazowa, wysoka opłata za instalację na infrastrukturze szpitala  
  (dla podmiotów wymagających pełnej izolacji danych)

---

### Konkurencja

- **Bezpośrednia**
  - Startupy MedTech (np. Aidoc, Zebra Medical Vision)
  - Skupienie na dużych szpitalach, wysokie koszty

- **Pośrednia**
  - Firmy teleradiologiczne (manualne opisy badań)

**Przewaga (USP):**
- Explainable AI (heatmapy, interpretowalność)
- Interaktywny czat kontekstowy
- Niska bariera wejścia (aplikacja webowa)

---

## 2. Strategia Marketingowa (Go-to-Market)

Zaufanie jako kluczowa waluta w branży medycznej.

---

### Faza 1: Walidacja i Pilotaże (Miesiące 1–6)

**Cel:**  
Pozyskanie 3 partnerskich klinik do darmowego pilotażu.

**Działania:**
- Cold mailing do dyrektorów medycznych
- Kontakty uczelniane i profesorskie
- Oferta: darmowy pilot + feedback

**Komunikat:**  
> „Przetestuj asystenta AI za darmo i skróć czas opisu badań”

---

### Faza 2: Budowanie Autorytetu (Miesiące 6–12)

- **Content Marketing**
  - White Papers porównujące diagnozę z AI i bez AI

- **LinkedIn**
  - Targetowanie CMO i radiologów
  - Publikacja case studies z pilotaży

- **Konferencje Medyczne**
  - Demo aplikacji (Streamlit)
  - Targi innowacji medycznych


---

## 3. Strategia Pozyskiwania Inwestorów (Fundraising)

**Etap:** Pre-Seed  

**Kapitał potrzebny na:**
- certyfikację medyczną (CE/MDR),
- serwery GPU,
- obsługę prawną.

---

### Źródła Finansowania

#### Granty Publiczne (Non-dilutive)
- NCBR – „Szybka Ścieżka”
- Fundusze UE (cyfryzacja ochrony zdrowia)

#### Akceleratory MedTech
- Mentoring + finansowanie (~50k EUR)
- Oddanie 5–7% udziałów

#### Business Angels
- Lekarze-inwestorzy
- Byli managerowie ochrony zdrowia

---

### Kluczowe Elementy Pitch Decku

- **Problem:**  
  „Lekarze toną w danych, pacjenci czekają tygodniami.”

- **Rozwiązanie:**  
  Działające MVP (demo > slajdy)

- **Trakcja:**  
  Wyniki pilotaży  
  *np. „500 przeanalizowanych badań w klinice X”*

- **Zespół:**  
  Kompetencje AI/Backend + doradcy medyczni

---

## 4. Analiza SWOT

### MOCNE STRONY (Strengths)
- Działające MVP (FastAPI + Streamlit)
- Nowoczesny stack (TorchXRayVision, LLM)
- Niskie koszty operacyjne
- Skalowalność chmurowa

### SŁABE STRONY (Weaknesses)
- Brak certyfikacji medycznej (CE/FDA)
- Mały zespół (brak lekarza na full-time)
- Ograniczony zbiór danych
- Brak HL7/FHIR w MVP

### SZANSE (Opportunities)
- Starzejące się społeczeństwo
- Braki kadrowe radiologów
- Rosnąca akceptacja AI
- Regulacje wymuszające cyfryzację

### ZAGROŻENIA (Threats)
- Duzi gracze (Siemens, GE)
- Zaostrzenie regulacji (AI Act)
- Odpowiedzialność prawna za błędy AI
- Opór środowiska lekarskiego

---

## 5. Roadmapa Rozwoju (Timeline)

### Q1 – Stabilizacja MVP (Obecnie)
- Finalizacja Backend/Frontend
- Testy bezpieczeństwa danych
- Dokumentacja techniczna i użytkowa

### Q2 – Pilotaż (Proof of Concept)
- Wdrożenia testowe (bez decyzji klinicznych)
- Zbieranie metryk (czas, trafność)
- Feedback od lekarzy

### Q3 – Certyfikacja & Seed
- Audyt prawny (RODO, MDR)
- Wnioski grantowe
- Start certyfikacji CE

### Q4 – Komercjalizacja v1.0
- Uzyskanie certyfikatów
- Pierwsze płatne wdrożenia
- Rozbudowa zespołu (sprzedaż, support)


<img width=100% height=50% alt="Oś czasu rozwoju projektu podzielona na 4 kwartały" src="https://github.com/user-attachments/assets/4fb16163-72d0-439e-8d66-8d89a136db0e" />