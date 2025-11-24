# Dzień 6 — OpenAI API: Konfiguracja, klucze i zarządzanie projektami

## Wprowadzenie

W poprzednim dniu poznałeś, czym jest LLM i jak działają tokeny. Teraz nauczysz się, jak skonfigurować OpenAI API — najpopularniejszy sposób korzystania z LLM w automatyzacjach i agentach AI. Dowiesz się, jak utworzyć konto, zarządzać kluczami API, organizować projekty i kontrolować koszty.

## Krok 1. OpenAI Playground — pierwsze kroki

### Czym jest OpenAI Playground?

**OpenAI Playground** to interaktywny interfejs do testowania modeli OpenAI przed użyciem ich w kodzie. To narzędzie podobne do ChatGPT, ale z większą kontrolą nad parametrami modelu.

### Jak uzyskać dostęp?

1. Wyszukaj w Google: **"OpenAI Playground"**
2. Kliknij pierwszy wynik: **platform.openai.com**
3. Zaloguj się lub zarejestruj (jeśli nie masz konta)

### Interfejs Playground

**Główne elementy:**

- **Pole tekstowe** — tutaj wpisujesz prompty (jak w ChatGPT)
- **Wybór modelu** — możesz wybrać różne modele (GPT-4, GPT-3.5, itp.)
- **Parametry modelu** — temperatura, max tokens, itp.
- **System message** — wiadomość systemowa (ważna dla agentów AI)

### Podstawowe parametry modelu

**Temperatura** (0-2):

- **Niska temperatura (0-0.3)**: Bardziej precyzyjne, mniej kreatywne odpowiedzi
- **Średnia temperatura (0.7-1)**: Balans między precyzją a kreatywnością
- **Wysoka temperatura (1.5-2)**: Bardziej kreatywne, mniej precyzyjne odpowiedzi

**Max Tokens**:

- Maksymalna liczba tokenów w odpowiedzi
- Przykład: 16,000 tokenów ≈ ~12,000 słów

**System Message**:

- Instrukcje dla modelu, jak ma się zachowywać
- Przykład: "Jesteś pomocnym asystentem specjalizującym się w automatyzacjach"
- **Bardzo ważne dla agentów AI** — omówimy to szczegółowo później

---

## Krok 2. Konfiguracja konta i płatności

### Krok 1: Dodanie karty kredytowej

**Dlaczego to konieczne?**

- OpenAI wystawia rachunki za użycie API
- Płacisz tylko za to, czego używasz (pay-as-you-go)
- Bez karty nie możesz korzystać z API

**Jak dodać kartę?**

1. W prawym górnym rogu kliknij **profil**
2. Przejdź do **Billing** (Rozliczenia)
3. Kliknij **Payment Methods** (Metody płatności)
4. Dodaj kartę kredytową

**Ważne:**

- Możesz zacząć z **$5** — wystarczy na cały kurs!
- OpenAI czasami daje **$5 kredytu** na start
- Możliwe, że przejdziesz cały kurs za darmo (z kredytem)

### Krok 2: Zrozumienie kosztów

**Dobra wiadomość:**

- API OpenAI jest **niedrogie** dla małych projektów
- Za **$1-5** możesz przejść cały kurs
- Płacisz tylko za tokeny, których używasz

**Przykład kosztów:**

```text
1000 wiadomości dziennie × 200 tokenów = 200,000 tokenów
Koszt (GPT-5 nano): ~$0.10 dziennie
Koszt miesięczny: ~$3
```

---

## Krok 3. Ceny modeli OpenAI (2025)

### Modele do automatyzacji i agentów AI

#### GPT-5 nano (Najlepszy do nauki — rekomendowany)

**Ceny:**

- Sprawdź aktualne ceny na: <https://openai.com/pl-PL/api/pricing/>

**Charakterystyka:**

- ✅ **Najszybszy i najtańszy** model z serii GPT-5
- ✅ Idealny do podsumowań i zadań klasyfikacji
- ✅ Doskonały do prostych automatyzacji
- ✅ **Idealny do nauki i testów**
- ✅ Niskie koszty — idealny dla początkujących

**Kiedy używać:**

- Nauka i eksperymenty
- Proste automatyzacje
- Podsumowania tekstu
- Klasyfikacja danych
- Gdy potrzebujesz szybkich odpowiedzi za niską cenę

**Przykład użycia:**

```text
Typowa rozmowa podczas nauki:
- Twoje pytanie: 100 tokenów
- Odpowiedź: 200 tokenów
- Koszt: bardzo niski (sprawdź aktualne ceny)
```

#### GPT-5 mini (Rekomendowany do większości zastosowań)

**Ceny:**

- Sprawdź aktualne ceny na: <https://openai.com/pl-PL/api/pricing/>

**Charakterystyka:**

- ✅ **Szybsza i tańsza** wersja GPT-5
- ✅ Idealna do jasno określonych zadań
- ✅ Doskonała jakość odpowiedzi
- ✅ **Rekomendowana dla większości automatyzacji i agentów AI**
- ✅ Obsługuje function calling i structured outputs

**Kiedy używać:**

- Wszystkie automatyzacje AI
- Większość agentów AI
- Zadania wymagające dobrej jakości za rozsądną cenę
- Projekty produkcyjne

#### GPT-5 (Flagowy model)

**Ceny:**

- Sprawdź aktualne ceny na: <https://openai.com/pl-PL/api/pricing/>

**Charakterystyka:**

- ✅ Najnowszy flagowy model OpenAI
- ✅ Zaawansowane możliwości w zakresie programowania
- ✅ Doskonały do zadań agentowych w różnych branżach
- ✅ Większy context window
- ⚠️ Droższy niż GPT-5 mini i nano

**Kiedy używać:**

- Złożone zadania wymagające najwyższej jakości
- Zaawansowane programowanie
- Złożone analizy
- Gdy potrzebujesz najlepszych możliwości modelu

#### GPT-5 pro (Najinteligentniejszy model)

**Ceny:**

- Sprawdź aktualne ceny na: <https://openai.com/pl-PL/api/pricing/>

**Charakterystyka:**

- ✅ **Najinteligentniejszy i najdokładniejszy** model z serii GPT-5
- ✅ Najwyższa precyzja odpowiedzi
- ✅ Najlepsze zrozumienie kontekstu
- ⚠️ Najdroższy model

**Kiedy używać:**

- Zadania wymagające najwyższej precyzji
- Krytyczne aplikacje biznesowe
- Gdy jakość jest ważniejsza niż koszt
- Specjalistyczne zastosowania

### Modele, których NIE powinniśmy używać do nauki

#### Modele o1, o3 mini (Reasoning Models)

**Ceny:**

- **Bardzo drogie** (setki dolarów za milion tokenów)

**Charakterystyka:**

- Modele z **test-time computation** (obliczenia w czasie testu)
- Długie czasy odpowiedzi (minuty)
- **Zbyt drogie** dla nauki i większości agentów AI
- Omówimy je w następnym dniu

**Kiedy mogą mieć sens:**

- Bardzo złożone zadania wymagające długiego rozumowania
- Gdy czas odpowiedzi nie jest krytyczny
- Specjalistyczne zastosowania wymagające głębokiego rozumowania

### Inne modele w API

- **DALL-E** — generowanie obrazów
- **Whisper** — transkrypcja audio
- **TTS (Text-to-Speech)** — synteza mowy
- **Embeddings** — wektoryzacja tekstu

**Uwaga:** W tym kursie skupiamy się na modelach tekstowych (GPT). Modele audio i obrazów omówimy później.

---

## Krok 4. Organizacja projektów

### Czym są projekty?

**Projekty** w OpenAI API to sposób organizacji kluczy API i śledzenia użycia. Każdy projekt może mieć:

- Własne klucze API
- Własne limity budżetowe
- Własnych członków (dla zespołów)

### Domyślny projekt

Gdy zakładasz konto, automatycznie masz **domyślny projekt**. Jest pusty i gotowy do użycia.

### Tworzenie nowego projektu

**Kiedy tworzyć nowy projekt?**

- Dla każdego większego projektu/klienta
- Gdy chcesz oddzielić budżety
- Gdy pracujesz w zespole
- Dla różnych środowisk (dev, production)

**Jak utworzyć projekt:**

1. W Playground kliknij **Dashboard** (lewy górny róg)
2. Kliknij **Projects** (lub ikonę folderu)
3. Kliknij **Create Project**
4. Nadaj nazwę (np. "Kurs n8n")
5. Kliknij **Create**

**Przykład struktury projektów:**

```text
📁 Kurs n8n
📁 Projekt klienta A
📁 Projekt klienta B
📁 Testy i eksperymenty
```

---

## Krok 5. Tworzenie i zarządzanie kluczami API

### Czym jest klucz API?

**Klucz API** to unikalny identyfikator, który pozwala Twojej aplikacji komunikować się z OpenAI API. To jak hasło — **musi być tajne**.

### Tworzenie klucza API

**Krok po kroku:**

1. Przejdź do **Dashboard** → **API Keys**
2. Wybierz projekt (lub użyj domyślnego)
3. Kliknij **Create New Secret Key**
4. Nadaj nazwę (np. "n8n-course-key")
5. Wybierz uprawnienia:
   - **All models** (rekomendowane w 99% przypadków)
   - **Specific models** (jeśli chcesz ograniczyć)
   - **Read-only** (tylko do odczytu)
6. Kliknij **Create Secret Key**
7. **WAŻNE:** Skopiuj klucz natychmiast — zobaczysz go tylko raz!

### Bezpieczeństwo kluczy API

**Zasady bezpieczeństwa:**

1. **Nigdy nie udostępniaj kluczy publicznie**
   - ❌ GitHub (nawet w prywatnych repozytoriach)
   - ❌ Screenshots
   - ❌ Email (chyba że szyfrowany)
   - ✅ Zmienne środowiskowe
   - ✅ Secure vault w n8n

2. **Rotuj klucze regularnie**
   - Co 3-6 miesięcy
   - Gdy podejrzewasz wyciek
   - Po zakończeniu projektu

3. **Używaj różnych kluczy dla różnych projektów**
   - Jeden klucz = jeden projekt
   - Łatwiejsze śledzenie użycia
   - Łatwiejsze zarządzanie

4. **Usuwaj nieużywane klucze**
   - Po zakończeniu projektu
   - Gdy zmieniasz klucz

### Zarządzanie kluczami

**Jak usunąć klucz:**

1. Przejdź do **Dashboard** → **API Keys**
2. Znajdź klucz do usunięcia
3. Kliknij **trzy kropki** (⋯) obok klucza
4. Kliknij **Delete**
5. Potwierdź usunięcie

**Jak wyłączyć wszystkie klucze w projekcie:**

1. Przejdź do **Settings** projektu
2. Kliknij **Disable all API keys**
3. Wszystkie klucze w projekcie zostaną wyłączone

---

## Krok 6. Ustawienia projektu i limity

### Ustawienia projektu

**Dostępne ustawienia:**

1. **Nazwa projektu** — możesz zmienić w każdej chwili
2. **Project ID** — unikalny identyfikator (nie można zmienić)
3. **Członkowie** — możesz dodać innych użytkowników
4. **Klucze API** — zarządzanie kluczami
5. **Limity** — budżety i alerty

### Ustawianie limitów budżetowych

**Dlaczego to ważne?**

- Kontrola kosztów
- Ochrona przed nieoczekiwanymi wydatkami
- Alerty o przekroczeniu budżetu

**Jak ustawić limity:**

1. Przejdź do **Settings** → **Limits**
2. **Budget Alert** (Alert budżetowy):
   - Ustaw kwotę (np. $10)
   - Otrzymasz email, gdy osiągniesz limit
3. **Hard Limit** (Twardy limit):
   - Ustaw maksymalną kwotę (np. $40/miesiąc)
   - API przestanie działać po osiągnięciu limitu

**Przykład konfiguracji:**

```text
Budget Alert: $10
Hard Limit: $40/miesiąc
```

**Rekomendacja:**

- Dla nauki: $5-10 limit
- Dla projektów: $20-50 limit
- Dla produkcji: wyższe limity + monitoring

### Śledzenie użycia

**Dashboard Usage:**

1. Przejdź do **Dashboard** → **Usage**
2. Zobaczysz:
   - **Dzienne wydatki** — wykres z każdym dniem
   - **Szczegóły** — ile wydałeś każdego dnia
   - **Projekty** — podział według projektów

**Przykład danych:**

```text
19 lutego: $0.38
20 lutego: $1.22
21 lutego: $0.05
3 marca: $1.64 (najdroższy dzień)
```

**Korzyści:**

- Identyfikacja dni z wysokim użyciem
- Planowanie budżetu
- Optymalizacja kosztów

---

## Krok 7. Regiony i bezpieczeństwo danych (GDPR)

### Region Europa

**Dla deweloperów w Europie:**

OpenAI oferuje możliwość wyboru **regionu Europa** dla nowych projektów.

**Korzyści:**

- ✅ **Dane nie są wysyłane do USA**
- ✅ Zgodność z **GDPR**
- ✅ Pełna ochrona danych
- ✅ OpenAI nie przechowuje danych

**Jak ustawić region Europa:**

1. Utwórz **nowy projekt**
2. W **Dashboard** wybierz **Europa** jako region
3. Projekt będzie działał w Europie

**Ważne:**

- Działa tylko dla **nowych projektów**
- Nie można zmienić regionu istniejącego projektu
- Jeśli mieszkasz w Europie i pracujesz dla firmy — **zdecydowanie użyj regionu Europa**

### Kontrole danych

**Dostępne opcje:**

- **Data Controls** — co jest widoczne, a co ukryte
- **Verification Methods** — metody weryfikacji projektów
- **Privacy Settings** — ustawienia prywatności

---

## Krok 8. Dokumentacja i szybki start

### Dostęp do dokumentacji

**Gdzie znaleźć dokumentację:**

1. W **Playground** kliknij **Documentation**
2. Lub bezpośrednio: <https://platform.openai.com/docs>

**Co znajdziesz w dokumentacji:**

- **Quick Start** — szybki start z API
- **Models** — wszystkie dostępne modele
- **Pricing** — aktualne ceny
- **Guides** — przewodniki i tutoriale
- **API Reference** — pełna dokumentacja API

### Szybki start — podsumowanie kroków

**Najszybsza ścieżka do rozpoczęcia:**

1. ✅ Zarejestruj się na platform.openai.com
2. ✅ Dodaj kartę kredytową (minimum $5)
3. ✅ Utwórz projekt (opcjonalnie)
4. ✅ Utwórz klucz API
5. ✅ Skopiuj klucz i użyj w n8n

**Gotowe!** Możesz teraz używać OpenAI API w swoich automatyzacjach.

---

## Rozszerzenia i zaawansowane koncepcje

### Service Accounts vs. Project Keys

**Service Accounts:**

- Dla aplikacji produkcyjnych
- Większa kontrola bezpieczeństwa
- Lepsze dla zespołów

**Project Keys:**

- Dla większości przypadków użycia
- Prostsze w zarządzaniu
- Wystarczające dla nauki i małych projektów

**Rekomendacja:** Zaczynaj od Project Keys, przejdź na Service Accounts gdy potrzebujesz większej kontroli.

### Monitoring i alerty

**Dostępne narzędzia:**

1. **Email alerts** — gdy osiągniesz limit budżetowy
2. **Usage dashboard** — śledzenie wydatków w czasie rzeczywistym
3. **API logs** — szczegółowe logi użycia (w niektórych planach)

**Best practices:**

- Sprawdzaj usage dashboard regularnie
- Ustaw alerty na rozsądnych poziomach
- Monitoruj nietypowe wzorce użycia

### Optymalizacja kosztów

**Strategie:**

1. **Używaj odpowiedniego modelu**
   - GPT-5 nano dla prostych zadań i nauki
   - GPT-5 mini dla większości automatyzacji i agentów AI
   - GPT-5 dla złożonych zadań wymagających wysokiej jakości
   - GPT-5 pro tylko dla krytycznych zastosowań wymagających najwyższej precyzji

2. **Optymalizuj prompty**
   - Krótsze prompty = mniej tokenów = niższe koszty
   - Używaj system messages efektywnie

3. **Cache'uj odpowiedzi**
   - Jeśli możesz, przechowuj odpowiedzi
   - Unikaj powtarzania tych samych zapytań

4. **Używaj streaming** (gdy możliwe)
   - Szybsze odpowiedzi
   - Lepsze UX

---

## Ćwiczenia praktyczne

### Ćwiczenie 1: Konfiguracja konta

1. Zarejestruj się na platform.openai.com
2. Dodaj kartę kredytową
3. Sprawdź, czy masz kredyt startowy ($5)
4. Przejdź do Dashboard i sprawdź swój balans

### Ćwiczenie 2: Eksploracja Playground

1. Otwórz OpenAI Playground
2. Wypróbuj różne modele:
   - GPT-5 nano (najtańszy, idealny do nauki)
   - GPT-5 mini (rekomendowany dla większości zastosowań)
   - GPT-5 (flagowy model)
3. Zmień temperaturę (0, 0.7, 1.5) i obserwuj różnice w odpowiedziach
4. Dodaj system message i zobacz, jak wpływa na odpowiedzi
5. Porównaj koszty i jakość odpowiedzi między modelami

### Ćwiczenie 3: Tworzenie projektu i klucza API

1. Utwórz nowy projekt o nazwie "Moje Automatyzacje"
2. Utwórz klucz API o nazwie "n8n-key"
3. Skopiuj klucz i zapisz w bezpiecznym miejscu (notatnik, password manager)
4. Sprawdź uprawnienia klucza

### Ćwiczenie 4: Ustawianie limitów

1. Przejdź do Settings → Limits
2. Ustaw Budget Alert na $5
3. Ustaw Hard Limit na $20/miesiąc
4. Sprawdź, czy alerty są włączone

### Ćwiczenie 5: Analiza kosztów

1. Przejdź do Dashboard → Usage
2. Jeśli masz już jakieś użycie, przeanalizuj:
   - Które dni były najdroższe?
   - Ile średnio wydajesz dziennie?
   - Który projekt zużywa najwięcej?
3. Zaplanuj budżet na następny miesiąc

### Ćwiczenie 6: Porównanie modeli

1. W Playground przetestuj ten sam prompt na:
   - GPT-5 nano
   - GPT-5 mini
   - GPT-5
2. Porównaj:
   - Jakość odpowiedzi
   - Czas odpowiedzi
   - Koszt (sprawdź aktualne ceny na <https://openai.com/pl-PL/api/pricing/>)
3. Zdecyduj, który model najlepiej pasuje do Twoich potrzeb
4. Dla zadań edukacyjnych wybierz GPT-5 nano lub GPT-5 mini

---

## Projekt praktyczny: "OpenAI API Manager"

Stwórz system do zarządzania i monitorowania użycia OpenAI API.

### Wymagania projektu

1. **Komponent 1: Dashboard użycia**
   - Zbieraj dane z OpenAI API (użyj webhook lub polling)
   - Wyświetl dzienne/miesięczne wydatki
   - Wykresy trendów
   - Zapisz do Google Sheets lub Airtable

2. **Komponent 2: Alerty budżetowe**
   - Monitoruj wydatki w czasie rzeczywistym
   - Wyślij email/SMS gdy zbliżasz się do limitu
   - Integracja z Pushover/SendGrid (opcjonalnie)

3. **Komponent 3: Analiza kosztów**
   - Identyfikuj najdroższe projekty
   - Sugeruj optymalizacje
   - Raporty tygodniowe/miesięczne

4. **Komponent 4: Rotacja kluczy**
   - Przypomnienia o rotacji kluczy (co 3 miesiące)
   - Automatyczne wyłączanie starych kluczy (opcjonalnie)
   - Logi zmian kluczy

### Rozszerzenia (opcjonalne)

- Integracja z n8n do automatycznego zarządzania
- Dashboard wizualizujący użycie
- Rekomendacje optymalizacji kosztów
- Integracja z systemami księgowymi

### Korzyści z projektu

- Praktyczne zrozumienie zarządzania API
- Narzędzie do codziennego użytku
- Doświadczenie w monitorowaniu i alertach
- Kontrola nad kosztami

---

## Podsumowanie kluczowych pojęć

| Pojęcie | Definicja |
|---------|-----------|
| **OpenAI Playground** | Interaktywny interfejs do testowania modeli |
| **API Key** | Unikalny identyfikator do komunikacji z API |
| **Projekt** | Organizacja kluczy API i śledzenie użycia |
| **Temperatura** | Parametr kontrolujący kreatywność odpowiedzi (0-2) |
| **System Message** | Instrukcje dla modelu, jak ma się zachowywać |
| **Budget Alert** | Powiadomienie email przy osiągnięciu limitu |
| **Hard Limit** | Twardy limit wydatków — API przestaje działać |
| **Region Europa** | Opcja dla deweloperów w Europie (GDPR) |
| **Service Account** | Konto usługowe dla aplikacji produkcyjnych |

---

## Linki do dokumentacji i zasobów

### Oficjalna dokumentacja

- **OpenAI Platform**: <https://platform.openai.com>
- **API Documentation**: <https://platform.openai.com/docs>
- **Pricing (PL)**: <https://openai.com/pl-PL/api/pricing/>
- **Pricing (EN)**: <https://openai.com/api/pricing>
- **Playground**: <https://platform.openai.com/playground>
- **Dashboard**: <https://platform.openai.com/account>

### Przewodniki

- **Quick Start Guide**: <https://platform.openai.com/docs/quickstart>
- **Best Practices**: <https://platform.openai.com/docs/guides>
- **Safety Best Practices**: <https://platform.openai.com/docs/guides/safety-best-practices>

### Narzędzia

- **Tokenizer**: <https://platform.openai.com/tokenizer>
- **Usage Dashboard**: <https://platform.openai.com/usage>
- **API Keys Management**: <https://platform.openai.com/api-keys>

### Społeczności i wsparcie

- **OpenAI Community Forum**: <https://community.openai.com>
- **OpenAI Discord**: Sprawdź na stronie OpenAI
- **Stack Overflow**: Tag `openai-api`

### Materiały edukacyjne

- **OpenAI Cookbook**: <https://cookbook.openai.com>
- **Examples**: <https://platform.openai.com/examples>
- **Tutorials**: Sprawdź w dokumentacji

---

## Następne kroki

W kolejnych dniach będziemy:

- Konfigurować OpenAI API w n8n
- Tworzyć pierwsze automatyzacje AI
- Używać system messages w agentach AI
- Optymalizować użycie tokenów
- Tworzyć agentów AI z OpenAI

**Pamiętaj**:

- Bezpieczeństwo kluczy API jest kluczowe — nigdy nie udostępniaj ich publicznie
- Ustaw limity budżetowe, aby kontrolować koszty
- Używaj odpowiedniego modelu dla danego zadania:
  - **GPT-5 nano** — do nauki i prostych zadań
  - **GPT-5 mini** — dla większości automatyzacji i agentów AI
  - **GPT-5** — dla złożonych zadań wymagających wysokiej jakości
- Jeśli jesteś w Europie, użyj regionu Europa dla zgodności z GDPR
- Sprawdzaj aktualne ceny na: <https://openai.com/pl-PL/api/pricing/>
