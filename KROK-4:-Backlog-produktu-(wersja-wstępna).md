# Cel
Wybrać minimalny, ale kompletny zestaw funkcji, który rozwiązuje kluczowy problem z KROK 3 i umożliwia przetestowanie hipotez wartości. Priorytetyzacja oparta na:  

**wpływie na wartość**, 
**krytyczności dla scenariuszy użycia**, 
**kosztach wdrożenia**

---

# Kryteria priorytetyzacji
**MUST HAVE** – absolutnie konieczne do przetestowania hipotez i realizacji głównego scenariusza.  
**SHOULD HAVE** – podnosi wartość MVP, ale nie jest krytyczne.  
**COULD HAVE** – opcjonalne dodatki, odkładane na później.  
**WON’T HAVE (na MVP)** – zbyt kosztowne, zbyt skomplikowane, niepotrzebne na tym etapie.

---

# Priorytetyzacja funkcji

## MUST HAVE (MVP)
- Czat z odpowiedzią AI  
- Interpretacja wyników badań w prostym języku  
- Strukturalna odpowiedź („co to znaczy / co robić / kiedy pilne”)  
- UI 
- Lokalna książka pacjenta
- Podstawowa personalizacja kontekstowa

### SHOULD HAVE (druga kolejność)
- Triage PILNE/NIEPILNE dla lekarzy  
- Konfiguracja on-premise (jako opcja instalacji, plan na przyszłość)  
- Audytowalność podstawowych logów technicznych  
- Prosty onboarding bez rejestracji  

### COULD HAVE (opcjonalne)
- Eksport PDF  
- Tryb „wersja dla kliniki” z mini dashboardem  
- Ulepszone modele personalizacji  
- Minimalne statystyki użycia offline  

### WON’T HAVE (na MVP – odłożone)
- Integracja z HIS  
- Zaawansowane workflow kliniczne  
- Rozbudowany panel administracyjny  
- Dashboard ROI dla kierownika  
- Obsługa wielu profili użytkownika na jednym koncie  

---

# Wybrany zakres MVP (ostateczny)

**MVP zawiera:**  
- Czat   
- Strukturalna odpowiedź  
- UI  
- Podstawowe bezpieczeństwo: szyfrowanie + brak zapisu danych  
- Tryb prywatny  
- Lokalna historia zapytań  
- Podstawowa personalizacja kontekstowa  

**MVP nie zawiera:**  
- Integracji z HIS  
- Dashboardów  
- Zaawansowanego triage klinicznego (tylko podstawowe wskazówki)  
- Eksportów, PDF, paneli zarządczych  
- Zaawansowanego logowania i SSO  

---

# Związek z hipotezami wartości

| Hipoteza | Jak adresuje ją MVP |
|----------|------------------|
| Skrócenie czasu odpowiedzi o 50% | Czat + generowanie natychmiastowych odpowiedzi |
| Zrozumiałość informacji | Interpretacja + struktura odpowiedzi |
| Redukcja follow-upów o 30% | Personalizacja kontekstowa + jasne wskazówki |
| Fragmentacja danych | Lokalna książka pacjenta |
| Zaufanie / bezpieczeństwo | Brak zapisu danych + szyfrowanie |
