# Dzień 11 — Tworzenie pierwszego workflow: Formularz do Airtable

## Wprowadzenie

W poprzednim dniu zainstalowałeś n8n lokalnie i poznałeś interfejs. Teraz stworzysz **pierwszy workflow** — prostą automatyzację, która zapisuje dane z formularza do Airtable. To fundament, na którym zbudujesz bardziej złożone automatyzacje i agentów AI w kolejnych dniach.

## Krok 1. Przygotowanie: Tworzenie nowego workflow

### Krok 1.1: Utworzenie workflow

1. W n8n kliknij **"New Workflow"** (Nowy workflow)
2. Zobaczysz pusty canvas (kanwa)
3. Kliknij na nazwę workflow (domyślnie "My workflow")
4. Nadaj nazwę, np. **"Airtable Form"**
5. **WAŻNE:** Kliknij **"Save"** (Zapisz) — zapisuj workflow regularnie!

### Krok 1.2: Ustawienia workflow

**Dostęp do ustawień:**

1. Kliknij **trzy kropki** (⋯) w prawym górnym rogu
2. Wybierz **"Settings"** (Ustawienia)

**Dostępne opcje:**

**Error Workflow:**

- Workflow, który uruchomi się w przypadku błędu
- Na razie zostaw puste (omówimy to później)

**Timezone (Strefa czasowa)** ⭐ **NAJWAŻNIEJSZE:**

- Wybierz swoją strefę czasową
- Przykład: **"Europe/Warsaw"**, **"Europe/Berlin"**, **"America/New_York"**
- **Dlaczego ważne?** Automatyzacje z datami/czasem będą używać tej strefy
- **Zapisz ustawienia!**

**Inne opcje:**

- Duplikowanie workflow
- Eksport/import workflow
- Pobieranie workflow

---

## Krok 2. Nawigacja po canvas (kanwie)

### Podstawowe operacje

**Przesuwanie canvas:**

- **Windows/Linux:** `Ctrl + Przeciągnij myszką`
- **macOS:** `Cmd + Przeciągnij myszką`

**Zoom (powiększanie/pomniejszanie):**

- **Scroll myszką** — powiększ/pomniejsz
- **Ctrl/Cmd + Scroll** — szybsze powiększanie
- Przyciski **"+"** i **"-"** w interfejsie

**Wyśrodkowanie:**

- Przycisk **"Center"** — wyśrodkuj wszystkie węzły

**Cofanie (Undo):**

- Przycisk **"Undo"** — cofnij ostatnią operację
- **Skrót klawiszowy:** `Ctrl/Cmd + Z`

### Widoki w edytorze

**Canvas (Kanwa):**

- Główny obszar do tworzenia workflow
- Węzły i połączenia

**Executions (Egzekucje):**

- Historia uruchomień tego workflow
- Status (sukces/błąd)
- Szczegóły wykonania

---

## Krok 3. Wyzwalacze (Triggers) — od czego zacząć

### Czym jest wyzwalacz?

**Wyzwalacz (Trigger)** to węzeł, który **rozpoczyna workflow**. Określa, **kiedy** i **jak** workflow ma się uruchomić.

**Zasada:** Każdy workflow **musi** zaczynać się od wyzwalacza!

### Typy wyzwalaczy w n8n

#### 1. Manual Trigger (Wyzwalacz ręczny)

**Co to jest:**

- Uruchamiasz workflow **ręcznie**
- Klikasz "Test Workflow" w n8n
- Używany do **testowania**

**Kiedy używać:**

- Podczas tworzenia i testowania workflow
- Do debugowania
- Do ręcznego uruchamiania

**Jak używać:**

1. Kliknij **"+"** (plus)
2. Wybierz **"Manual Trigger"**
3. Kliknij **"Test Workflow"** — workflow się uruchomi

#### 2. Schedule Trigger (Wyzwalacz czasowy)

**Co to jest:**

- Uruchamia workflow **automatycznie** o określonym czasie
- Możesz ustawić: codziennie, co godzinę, co minutę, itp.

**Przykłady:**

- **Codziennie o północy** — raporty dzienne
- **Co 10 minut** — sprawdzanie nowych danych
- **Co tydzień** — cotygodniowe podsumowania

**Jak skonfigurować:**

1. Wybierz **"Schedule Trigger"**
2. Ustaw częstotliwość (np. "Every 10 minutes")
3. Ustaw czas (np. "At 00:00")

#### 3. Webhook Trigger (Wyzwalacz webhook)

**Co to jest:**

- Workflow uruchamia się, gdy otrzyma **żądanie HTTP**
- Inne aplikacje mogą wywołać Twój workflow przez URL

**Kiedy używać:**

- Integracja z innymi systemami
- Wywoływanie workflow z innych workflow
- Publiczne API endpoints

#### 4. Event Trigger (Wyzwalacz zdarzeń)

**Co to jest:**

- Uruchamia się, gdy **zdarzenie** nastąpi w zewnętrznym serwisie
- Przykłady: nowy email, nowy wpis w Airtable, nowe wydarzenie w kalendarzu

**Dostępne wyzwalacze zdarzeń (2025):**

- **Airtable** — nowy rekord
- **Gmail** — nowy email
- **Google Calendar** — nowe wydarzenie
- **Google Sheets** — zmiana w arkuszu
- **GitHub** — nowy issue, push, itp.
- **Slack** — nowa wiadomość
- **Facebook** — nowy lead
- **HubSpot** — nowy kontakt
- **i wiele innych...**

#### 5. Form Trigger (Wyzwalacz formularza) ⭐ (Używamy w tym dniu)

**Co to jest:**

- Tworzy **formularz HTML**, który można osadzić na stronie
- Gdy użytkownik wypełni formularz, workflow się uruchamia

**Kiedy używać:**

- Zbieranie danych od użytkowników
- Rejestracje, zapisy
- Kontakt z klientami
- Ankiety

**Zalety:**

- Nie potrzebujesz własnej strony internetowej
- n8n generuje formularz automatycznie
- Otrzymujesz dane bezpośrednio w workflow

#### 6. Inne wyzwalacze

- **Chat Trigger** — rozmowa przez chat
- **Error Trigger** — obsługa błędów
- **Local File Trigger** — zmiany w plikach lokalnych
- **Execute Workflow** — wywołanie z innego workflow

---

## Krok 4. Tworzenie formularza — Form Trigger

### Scenariusz: Rezerwacja pokoju hotelowego

**Cel:** Stworzyć formularz, gdzie użytkownicy mogą rezerwować pokoje, a dane automatycznie zapisują się do Airtable.

### Krok 4.1: Dodanie Form Trigger

1. Kliknij **"+"** (plus) na canvas
2. Wyszukaj **"Form Trigger"** lub znajdź w kategorii "Trigger"
3. Kliknij **"Form Trigger"**

### Krok 4.2: Konfiguracja formularza

**Podstawowe ustawienia:**

**Form Title (Tytuł formularza):**

- Przykład: **"Rezerwacja pokoju"**
- Wyświetla się na górze formularza

**Form Description (Opis formularza):**

- Przykład: **"Jaki pokój lubisz?"**
- Opcjonalny opis pod tytułem

**Authentication (Uwierzytelnianie):**

- Na razie: **"None"** (Brak)
- Możesz dodać później (np. API key)

### Krok 4.3: Dodawanie pól formularza

**Pole 1: Imię i nazwisko (Text)**

1. Kliknij **"Add Form Field"** (Dodaj pole formularza)
2. **Field Name:** `Name` (lub "Imię i nazwisko")
3. **Field Type:** `Text`
4. **Placeholder:** `Wpisz swoje imię i nazwisko`
5. **Required:** ✅ (Pole wymagane)
6. Kliknij **"Add"**

**Pole 2: Wybór pokoju (Dropdown)**

1. Kliknij **"Add Form Field"**
2. **Field Name:** `Room` (lub "Pokój")
3. **Field Type:** `Dropdown` (Lista rozwijana)
4. **Options:**
   - `Standard Room` (Pokój standardowy)
   - `Single Room` (Pokój jednoosobowy)
   - `Deluxe Room` (Pokój deluxe)
   - `Suite` (Apartament)
5. **Required:** ✅ (Pole wymagane)
6. Kliknij **"Add"**

**Pole 3: Dodatkowe opcje (Multiple Choice) — Opcjonalne**

1. Kliknij **"Add Form Field"**
2. **Field Name:** `Extras` (lub "Dodatki")
3. **Field Type:** `Multiple Choice` (Wybór wielokrotny)
4. **Options:**
   - `Breakfast` (Śniadanie)
   - `Parking` (Parking)
   - `WiFi` (WiFi)
5. **Required:** ❌ (Opcjonalne)
6. Kliknij **"Add"**

### Krok 4.4: Testowanie formularza

**Test URL (Testowy adres URL):**

1. Kliknij **"Test Step"** (Testuj krok) po lewej stronie
2. Zobaczysz **testowy formularz**
3. Wypełnij formularz:
   - Imię: **"Arnie"**
   - Pokój: **"Single Room"**
4. Kliknij **"Submit"** (Wyślij)

**Co się dzieje:**

- Formularz się wysyła
- Workflow się uruchamia
- Dane pojawiają się po prawej stronie węzła

**Sprawdzanie danych:**

Po prawej stronie węzła zobaczysz:

- **Table View** — dane w formie tabeli
- **JSON View** — dane w formacie JSON
- **Schema** — struktura danych (przydatne później)

**Przykład danych:**

```json
{
  "Name": "Arnie",
  "Room": "Single Room",
  "Extras": [],
  "Submitted At": "2025-11-15T10:30:00+01:00"
}
```

**Ważne:**

- **Submitted At** — automatyczna data/czas (używa Twojej strefy czasowej!)
- Sprawdź, czy czas jest poprawny (powinien odpowiadać Twojej strefie czasowej)

### Krok 4.5: Production URL (Produkcyjny adres URL)

**Aktywacja workflow:**

1. Przełącz workflow na **"Active"** (Aktywny)
   - Przycisk w prawym górnym rogu
   - Workflow musi być aktywny, aby Production URL działał

2. Kliknij węzeł **Form Trigger**

3. Kliknij **"Production URL"**

4. Skopiuj adres URL (np. `http://localhost:5678/form/abc123`)

**Użycie Production URL:**

- **Osadź na stronie internetowej:**

  ```html
  <iframe src="http://localhost:5678/form/abc123"></iframe>
  ```

- **Wyślij link do użytkowników:**
  - Użytkownicy mogą wypełnić formularz przez link
  - Dane automatycznie trafią do workflow

**Ważne:**

- **Test URL** — tylko do testów w n8n
- **Production URL** — do użycia przez innych użytkowników
- **Lokalna instalacja:** URL działa tylko na Twoim komputerze
- **Dla produkcji:** Musisz hostować n8n (omówimy później)

---

## Krok 5. Integracja z Airtable

### Krok 5.1: Przygotowanie Airtable

**Utworzenie konta Airtable:**

1. Przejdź na <https://airtable.com>
2. Utwórz **darmowe konto** (jeśli nie masz)
3. Zaloguj się

**Utworzenie bazy danych:**

1. Kliknij **"Add a base"** (Dodaj bazę)
2. Wybierz **"Start from scratch"** (Zacznij od zera)
3. Nadaj nazwę: **"Test Airtable"** (lub dowolną)
4. Kliknij **"Create base"**

**Konfiguracja tabeli:**

1. **Usuń niepotrzebne pola:**
   - Zostaw tylko pola, których potrzebujesz
   - Dla naszego przykładu: **"Name"** i **"Room"**

2. **Dodaj pola (jeśli potrzebne):**
   - Kliknij **"+"** (dodaj pole)
   - **Name** — typ: **Single line text**
   - **Room** — typ: **Single line text**

3. **Zapisz zmiany**

### Krok 5.2: Uzyskanie API Token

**Krok po kroku:**

1. W Airtable kliknij **swoje imię** (prawy górny róg)
2. Wybierz **"Developer hub"** (Centrum dewelopera)
3. Kliknij **"Personal access tokens"** (Osobiste tokeny dostępu)
4. Kliknij **"Create new token"** (Utwórz nowy token)

**Konfiguracja tokenu:**

**Token Name (Nazwa tokenu):**

- Przykład: **"n8n-integration"**

**Scopes (Uprawnienia):**

- ✅ **data.records:read** — odczyt rekordów
- ✅ **data.records:write** — zapis rekordów
- ✅ **schema.bases:read** — odczyt schematu bazy

**Access (Dostęp):**

- Kliknij **"+"** (plus)
- Wybierz swoją bazę: **"Test Airtable"**
- Kliknij **"Create token"** (Utwórz token)

**WAŻNE:**

- **Skopiuj token natychmiast** — zobaczysz go tylko raz!
- Zapisz token w bezpiecznym miejscu
- Jeśli zgubisz, utwórz nowy token

### Krok 5.3: Konfiguracja węzła Airtable w n8n

**Dodanie węzła Airtable:**

1. Kliknij **"+"** (plus) po węźle Form Trigger
2. Wyszukaj **"Airtable"**
3. Wybierz **"Airtable"** węzeł

**Konfiguracja credentials:**

1. Kliknij **"Create New Credential"** (Utwórz nowe poświadczenia)
2. **Credential Name:** `Airtable Test` (lub dowolna nazwa)
3. **Access Token:** Wklej token z Airtable
4. Kliknij **"Save"** (Zapisz)
5. Status powinien być **zielony** ✅

**Wybór operacji:**

1. **Operation:** Wybierz **"Create"** (Utwórz)
   - Tworzy nowy rekord w Airtable

2. **Base:** Wybierz swoją bazę
   - n8n automatycznie wykryje dostępne bazy
   - Wybierz **"Test Airtable"**

3. **Table:** Wybierz tabelę
   - n8n automatycznie wykryje tabele
   - Wybierz swoją tabelę (zwykle "Table 1")

### Krok 5.4: Mapowanie danych (Fields to Send)

**Jak działa mapowanie:**

- **Lewa strona:** Dane z poprzedniego węzła (Form Trigger)
- **Środek:** Wybór danych do mapowania
- **Prawa strona:** Pola w Airtable

**Konfiguracja mapowania:**

**Pole 1: Name**

1. Kliknij pole **"Name"** w sekcji "Fields to Send"
2. Kliknij **"Expression"** (Wyrażenie)
3. Kliknij **"Schema"** (Schemat) — zobaczysz dostępne dane
4. Wybierz: `{{ $json["Name"] }}`
   - Lub po prostu: `{{ $json.Name }}`
5. To mapuje pole "Name" z formularza do pola "Name" w Airtable

**Pole 2: Room**

1. Kliknij pole **"Room"** w sekcji "Fields to Send"
2. Kliknij **"Expression"**
3. Wybierz: `{{ $json["Room"] }}`
   - Lub: `{{ $json.Room }}`
4. To mapuje pole "Room" z formularza do pola "Room" w Airtable

**Automatyczne wykrywanie:**

- n8n automatycznie wykrywa pola w Airtable
- Jeśli pola mają takie same nazwy, możesz użyć automatycznego mapowania
- Dla większej kontroli używaj wyrażeń (expressions)

### Krok 5.5: Testowanie integracji

**Test Step (Test pojedynczego węzła):**

1. Kliknij **"Test Step"** w węźle Airtable
2. n8n użyje danych z poprzedniego węzła
3. Sprawdź wynik:
   - Status: **Zielony** ✅
   - Powinieneś zobaczyć utworzony rekord

**Test całego workflow:**

1. Wróć do węzła **Form Trigger**
2. Kliknij **"Test Workflow"**
3. Wypełnij formularz:
   - Name: **"John"**
   - Room: **"Deluxe Room"**
4. Kliknij **"Submit"**

**Weryfikacja:**

1. Sprawdź **Executions** (Egzekucje) w n8n
   - Powinieneś zobaczyć udane wykonanie
   - Status: **Zielony** ✅

2. Sprawdź **Airtable**
   - Otwórz swoją bazę danych
   - Powinieneś zobaczyć nowy rekord:
     - Name: **"John"**
     - Room: **"Deluxe Room"**

**Gratulacje!** 🎉 Twój pierwszy workflow działa!

---

## Krok 6. Aktywacja i użycie Production URL

### Aktywacja workflow

**Przełączanie workflow:**

1. W prawym górnym rogu znajdź przełącznik **"Inactive/Active"**
2. Kliknij, aby przełączyć na **"Active"**
3. Workflow jest teraz aktywny

**Ważne:**

- **Inactive** — workflow nie działa (tylko testy)
- **Active** — workflow działa (Production URL dostępny)

### Użycie Production URL

**Krok 1: Skopiuj Production URL**

1. Kliknij węzeł **Form Trigger**
2. Kliknij **"Production URL"**
3. Skopiuj adres URL

**Krok 2: Użyj URL**

**Opcja 1: Bezpośredni link**

- Wyślij link do użytkowników
- Użytkownicy wypełniają formularz przez link

**Opcja 2: Osadzenie na stronie**

```html
<iframe src="http://localhost:5678/form/abc123" 
        width="100%" 
        height="500px">
</iframe>
```

**Opcja 3: Test w przeglądarce**

- Wklej URL w przeglądarce
- Wypełnij formularz
- Sprawdź, czy dane trafiają do Airtable

**Przykład użycia:**

1. Otwórz Production URL w przeglądarce
2. Wypełnij formularz:
   - Name: **"Maria"**
   - Room: **"Suite"**
3. Kliknij **"Submit"**
4. Sprawdź Airtable — powinien pojawić się nowy rekord!

**Ważne dla lokalnej instalacji:**

- Production URL działa **tylko na Twoim komputerze**
- Inni użytkownicy nie mogą użyć tego URL (chyba że hostujesz n8n)
- Do testów lokalnych — wystarczy
- Do produkcji — potrzebujesz hostingu (omówimy później)

---

## Krok 7. Wyrażenia (Expressions) w n8n

### Czym są wyrażenia?

**Wyrażenia (Expressions)** to sposób na **dynamiczne** używanie danych z poprzednich węzłów.

**Składnia:**

```javascript
{{ $json["field_name"] }}
// lub
{{ $json.field_name }}
```

### Przykłady wyrażeń

**Podstawowe:**

```javascript
{{ $json.Name }}              // Pole "Name"
{{ $json.Room }}              // Pole "Room"
{{ $json["Submitted At"] }}   // Pole z spacją (użyj nawiasów)
```

**Operacje na danych:**

```javascript
{{ $json.Name.toUpperCase() }}           // WIELKIE LITERY
{{ $json.Name.toLowerCase() }}           // małe litery
{{ $json.Name + " - " + $json.Room }}    // Łączenie tekstów
```

**Warunki:**

```javascript
{{ $json.Room === "Deluxe Room" ? "VIP" : "Standard" }}
```

**Więcej o wyrażeniach w kolejnych dniach!**

---

## Krok 8. Best Practices i wskazówki

### Zawsze zapisuj workflow

**Zapisywanie:**

- Kliknij **"Save"** regularnie (Ctrl/Cmd + S)
- n8n automatycznie zapisuje, ale lepiej zapisywać ręcznie
- Nie trać pracy!

### Testuj krok po kroku

**Strategia testowania:**

1. **Test Step** — testuj każdy węzeł osobno
2. **Test Workflow** — testuj cały workflow
3. **Production URL** — testuj z prawdziwymi danymi

### Sprawdzaj Executions

**Korzyści:**

- Widzisz historię wszystkich uruchomień
- Możesz debugować błędy
- Sprawdzasz, czy dane są poprawne

### Używaj odpowiednich nazw

**Dobre praktyki:**

- **Workflow:** Opisowa nazwa (np. "Hotel Room Booking")
- **Węzły:** Krótkie, opisowe nazwy
- **Credentials:** Nazwa wskazująca użycie (np. "Airtable Production")

### Dokumentacja jest Twoim przyjacielem

**Gdzie szukać pomocy:**

- **W węźle:** Kliknij ikonę dokumentacji (📖)
- **Oficjalna dokumentacja:** <https://docs.n8n.io>
- **Forum:** <https://community.n8n.io>

---

## Rozszerzenia i zaawansowane koncepcje

### Dodatkowe pola w formularzu

**Typy pól dostępne w Form Trigger (2025):**

- **Text** — tekst jednoliniowy
- **Textarea** — tekst wieloliniowy
- **Number** — liczby
- **Email** — adres email (walidacja)
- **URL** — adres URL (walidacja)
- **Date** — data
- **Time** — czas
- **DateTime** — data i czas
- **Dropdown** — lista rozwijana (jedna opcja)
- **Multiple Choice** — wybór wielokrotny
- **Checkbox** — checkbox (tak/nie)
- **File** — upload plików

**Przykład rozszerzonego formularza:**

- Name (Text)
- Email (Email)
- Room (Dropdown)
- Check-in Date (Date)
- Check-out Date (Date)
- Special Requests (Textarea)
- Extras (Multiple Choice)

### Walidacja danych

**W n8n możesz dodać walidację:**

1. Dodaj węzeł **"IF"** po Form Trigger
2. Sprawdź warunki:
   - Czy email jest poprawny?
   - Czy data check-out jest po check-in?
   - Czy wszystkie wymagane pola są wypełnione?

**Przykład:**

```
IF: {{ $json.Email.includes("@") }}
  → Kontynuuj do Airtable
ELSE
  → Zwróć błąd
```

### Obsługa błędów

**Co zrobić, gdy Airtable nie działa?**

1. Dodaj węzeł **"Error Trigger"** (opcjonalnie)
2. Dodaj węzeł **"Notify"** — wyślij email/powiadomienie o błędzie
3. Loguj błędy do pliku lub bazy danych

**Więcej o obsłudze błędów w kolejnych dniach!**

---

## Ćwiczenia praktyczne

### Ćwiczenie 1: Podstawowy formularz

1. Utwórz nowy workflow
2. Dodaj **Form Trigger**
3. Dodaj 3 pola:
   - Name (Text, required)
   - Email (Email, required)
   - Message (Textarea, optional)
4. Przetestuj formularz
5. Sprawdź dane w JSON View

### Ćwiczenie 2: Integracja z Airtable

1. Utwórz konto Airtable (jeśli nie masz)
2. Utwórz nową bazę z tabelą:
   - Name (Text)
   - Email (Text)
   - Message (Text)
3. Uzyskaj API Token
4. Skonfiguruj węzeł Airtable w n8n
5. Zmapuj dane z formularza do Airtable
6. Przetestuj cały workflow

### Ćwiczenie 3: Rozszerzony formularz

1. Utwórz formularz rezerwacji z:
   - Name (Text)
   - Email (Email)
   - Room Type (Dropdown: Standard, Deluxe, Suite)
   - Check-in Date (Date)
   - Check-out Date (Date)
   - Guests (Number)
   - Special Requests (Textarea)
2. Zmapuj wszystkie pola do Airtable
3. Przetestuj z różnymi danymi

### Ćwiczenie 4: Production URL

1. Aktywuj workflow
2. Skopiuj Production URL
3. Otwórz URL w przeglądarce (lub wyślij do znajomego)
4. Wypełnij formularz przez Production URL
5. Sprawdź, czy dane trafiły do Airtable

### Ćwiczenie 5: Debugowanie

1. Celowo wprowadź błąd (np. nieprawidłowy token Airtable)
2. Uruchom workflow
3. Sprawdź **Executions** — zobaczysz błąd
4. Napraw błąd
5. Uruchom ponownie — powinno działać

---

## Projekt praktyczny: "System Rezerwacji z Formularzem"

Stwórz kompletny system rezerwacji z formularzem i integracją z Airtable.

### Wymagania projektu

1. **Komponent 1: Formularz rezerwacji**
   - Name (Text, required)
   - Email (Email, required)
   - Phone (Text, required)
   - Room Type (Dropdown: Standard, Deluxe, Suite, Presidential)
   - Check-in Date (Date, required)
   - Check-out Date (Date, required)
   - Number of Guests (Number, required)
   - Special Requests (Textarea, optional)

2. **Komponent 2: Integracja z Airtable**
   - Utwórz bazę danych w Airtable
   - Wszystkie pola z formularza
   - Dodatkowe pola:
     - Booking ID (automatyczny)
     - Status (domyślnie: "Pending")
     - Created At (automatyczna data)

3. **Komponent 3: Walidacja danych**
   - Sprawdź, czy check-out jest po check-in
   - Sprawdź, czy email jest poprawny
   - Sprawdź, czy wszystkie wymagane pola są wypełnione

4. **Komponent 4: Potwierdzenie**
   - Po zapisaniu do Airtable wyślij potwierdzenie (opcjonalnie)
   - Wyświetl komunikat "Dziękujemy za rezerwację!"

### Rozszerzenia (opcjonalne)

- Email potwierdzenia (SendGrid/Gmail)
- Generowanie unikalnego Booking ID
- Sprawdzanie dostępności pokoi
- Integracja z kalendarzem (Google Calendar)
- Powiadomienia dla administratora

### Korzyści z projektu

- Praktyczne zrozumienie workflow w n8n
- Doświadczenie z formularzami
- Integracja z Airtable
- Gotowy system do użycia

---

## Podsumowanie kluczowych pojęć

| Pojęcie | Definicja |
|---------|-----------|
| **Workflow** | Przepływ pracy — sekwencja węzłów wykonujących zadania |
| **Trigger** | Wyzwalacz — węzeł rozpoczynający workflow |
| **Form Trigger** | Wyzwalacz tworzący formularz HTML |
| **Canvas** | Kanwa — wizualny edytor workflow |
| **Expression** | Wyrażenie — dynamiczne używanie danych z poprzednich węzłów |
| **Credentials** | Poświadczenia — bezpieczne przechowywanie kluczy API |
| **Test URL** | Testowy adres URL — tylko do testów w n8n |
| **Production URL** | Produkcyjny adres URL — do użycia przez użytkowników |
| **Active/Inactive** | Status workflow — aktywny (działa) lub nieaktywny (tylko testy) |
| **Executions** | Egzekucje — historia uruchomień workflow |

---

## Linki do dokumentacji i zasobów

### Dokumentacja n8n (2025)

- **n8n Documentation**: <https://docs.n8n.io>
- **Form Trigger Guide**: <https://docs.n8n.io/integrations/builtin/trigger-nodes/>
- **Airtable Node**: <https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.airtable/>
- **Expressions Guide**: <https://docs.n8n.io/code/expressions/>

### Airtable

- **Airtable Website**: <https://airtable.com>
- **Airtable API Documentation**: <https://airtable.com/api>
- **Personal Access Tokens**: <https://airtable.com/developers/web/guides/personal-access-tokens>
- **Airtable Pricing**: <https://airtable.com/pricing>

### Tutoriale i przykłady

- **n8n YouTube**: <https://www.youtube.com/c/n8n-io>
- **n8n Templates**: <https://n8n.io/workflows>
- **n8n Community Forum**: <https://community.n8n.io>

---

## Następne kroki

W kolejnych dniach będziemy:

- Udostępniać i importować workflow
- Tworzyć bardziej złożone automatyzacje
- Używać różnych typów wyzwalaczy
- Integrować więcej serwisów
- Budować pierwsze automatyzacje AI

**Pamiętaj**:

- **Zawsze zapisuj workflow** — nie trać pracy!
- **Testuj krok po kroku** — łatwiej znaleźć błędy
- **Używaj Production URL** tylko gdy workflow jest aktywny
- **Sprawdzaj Executions** — to Twoja historia i debugowanie
- **Dokumentacja jest Twoim przyjacielem** — używaj jej!

**Gratulacje!** 🎉 Stworzyłeś swój pierwszy workflow!
