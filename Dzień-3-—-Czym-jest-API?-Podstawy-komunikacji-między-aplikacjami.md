# Dzień 3 - Czym jest API? Podstawy komunikacji między aplikacjami

## Wprowadzenie

W poprzednich dniach poznaliśmy automatyzacje, automatyzacje AI i agentów AI. Wszystkie te systemy łączą się z różnymi serwisami za pomocą **API (Application Programming Interface)**. W tym dniu nauczysz się, czym dokładnie jest API, jak działa i dlaczego jest kluczowe w budowaniu automatyzacji i agentów AI.

## Krok 1. Podstawowa definicja API

**API (Application Programming Interface)** to interfejs programowania aplikacji — zestaw definicji i protokołów, które umożliwiają komunikację między różnymi komponentami oprogramowania.

### Prosta analogia: Restauracja

Wyobraź sobie restaurację:
- **Menu** = dokumentacja API (co możesz zamówić)
- **Kelner** = API (przekazuje zamówienie do kuchni)
- **Kuchnia** = serwer (przygotowuje danie)
- **Ty** = klient (składasz zamówienie)

API działa podobnie — jest pośrednikiem między klientem (Twoja aplikacja) a serwerem (usługa, z którą chcesz się komunikować).

### Przykład z życia codziennego

Gdy otwierasz aplikację pogodową na telefonie:
1. **Telefon (klient)** wysyła żądanie: "Jaka jest pogoda w Warszawie?"
2. **API** przekazuje to żądanie do serwera pogodowego
3. **Serwer pogodowy** przetwarza żądanie i zwraca odpowiedź: "20°C, słonecznie"
4. **API** przekazuje odpowiedź z powrotem do telefonu
5. **Aplikacja** wyświetla informacje na ekranie

Wszystko to dzieje się automatycznie w tle, bez Twojej wiedzy o szczegółach technicznych.

## Krok 2. Architektura API: Klient i Serwer

Każda komunikacja przez API składa się z dwóch głównych komponentów:

### Klient (Client)

- Aplikacja, która **wysyła żądania**
- Może to być: aplikacja mobilna, przeglądarka, inna aplikacja, n8n workflow
- Przykład: Twój telefon z aplikacją pogodową

### Serwer (Server)

- Aplikacja, która **odpowiada na żądania**
- Przechowuje dane i logikę biznesową
- Przykład: baza danych pogodowej, serwis OpenAI, Airtable

### Schemat komunikacji

```
Klient → [Żądanie] → API → Serwer
Klient ← [Odpowiedź] ← API ← Serwer
```

## Krok 3. Jak działają API? Protokół HTTP

Większość współczesnych API używa protokołu **HTTP (HyperText Transfer Protocol)** — tego samego, który używasz do przeglądania stron internetowych.

### Metody HTTP (najważniejsze)

1. **GET** — pobieranie danych (np. "Pokaż mi pogodę")
2. **POST** — wysyłanie nowych danych (np. "Dodaj nowy wpis do Airtable")
3. **PUT** — aktualizacja istniejących danych
4. **DELETE** — usuwanie danych

### Przykład żądania HTTP

```http
GET https://api.openweathermap.org/data/2.5/weather?q=Warsaw&appid=YOUR_API_KEY
```

To żądanie:
- Używa metody **GET** (pobieranie danych)
- Wysyła zapytanie do serwera pogodowego
- Prosi o pogodę dla Warszawy
- Zawiera klucz API do autoryzacji

### Przykład odpowiedzi HTTP

```json
{
  "name": "Warsaw",
  "main": {
    "temp": 20.5,
    "humidity": 65
  },
  "weather": [{
    "description": "clear sky"
  }]
}
```

Odpowiedź jest w formacie **JSON (JavaScript Object Notation)** — czytelnym formacie danych używanych przez większość API.

## Krok 4. Typy API w kontekście automatyzacji

### REST API (Representational State Transfer)

- Najpopularniejszy typ API
- Używa standardowych metod HTTP (GET, POST, PUT, DELETE)
- Dane zwracane w formacie JSON
- Przykłady: OpenAI API, Airtable API, Google Sheets API

### GraphQL API

- Alternatywa dla REST
- Pozwala na precyzyjne określenie, jakie dane potrzebujesz
- Jeden endpoint zamiast wielu
- Przykład: GitHub API (częściowo)

### WebSocket API

- Połączenie dwukierunkowe w czasie rzeczywistym
- Używane do czatów, powiadomień
- Przykład: Telegram Bot API (częściowo)

## Krok 5. Autoryzacja i bezpieczeństwo API

Aby korzystać z API, zwykle potrzebujesz **klucza API (API Key)** — unikalnego identyfikatora, który potwierdza Twoją tożsamość.

### Typy autoryzacji

1. **API Key** — prosty klucz w nagłówku żądania
   ```
   Authorization: Bearer YOUR_API_KEY
   ```

2. **OAuth 2.0** — bardziej zaawansowany, używany przez Google, Facebook
   - Pozwala aplikacji działać w imieniu użytkownika
   - Bezpieczniejszy niż API Key

3. **Basic Authentication** — login i hasło (rzadko używane)

### Bezpieczeństwo — dobre praktyki

- **Nigdy nie udostępniaj kluczy API** publicznie (GitHub, screenshots)
- Używaj zmiennych środowiskowych do przechowywania kluczy
- Rotuj klucze regularnie
- Używaj różnych kluczy dla różnych środowisk (dev, production)

## Krok 6. Dokumentacja API

Każde API ma **dokumentację**, która opisuje:
- Jakie endpointy są dostępne
- Jakie parametry są wymagane
- Jakie dane zwraca API
- Przykłady użycia

### Przykłady dokumentacji

- **OpenAI API**: https://platform.openai.com/docs/api-reference
- **Airtable API**: https://airtable.com/api
- **Google Sheets API**: https://developers.google.com/sheets/api

### Jak czytać dokumentację API?

1. Znajdź sekcję "Getting Started" lub "Quick Start"
2. Sprawdź wymagane nagłówki (autoryzacja)
3. Znajdź endpoint, którego potrzebujesz
4. Sprawdź przykłady żądań i odpowiedzi
5. Przetestuj w narzędziu jak Postman lub bezpośrednio w n8n

## Krok 7. API w kontekście n8n i automatyzacji

W n8n większość węzłów komunikuje się z zewnętrznymi serwisami przez API:

### Przykłady węzłów API w n8n

1. **OpenAI** — komunikacja z ChatGPT przez OpenAI API
2. **Airtable** — zapisywanie/odczytywanie danych przez Airtable API
3. **Google Sheets** — manipulacja arkuszami przez Google Sheets API
4. **Pinecone** — zapisywanie/odczytywanie wektorów przez Pinecone API
5. **HTTP Request** — uniwersalny węzeł do komunikacji z dowolnym API

### Jak n8n upraszcza pracę z API?

- **Nie musisz pisać kodu** — n8n generuje żądania HTTP za Ciebie
- **Wizualny interfejs** — łatwiej zrozumieć przepływ danych
- **Automatyczna autoryzacja** — n8n zarządza kluczami API
- **Obsługa błędów** — n8n automatycznie obsługuje błędy API

## Krok 8. Przykład: Jak działa API w praktyce

### Scenariusz: Automatyzacja zapisu do Airtable

1. **Wyzwalacz**: Formularz na stronie internetowej
2. **Klient (n8n)**: Wysyła żądanie POST do Airtable API
   ```json
   POST https://api.airtable.com/v0/YOUR_BASE_ID/Table1
   Headers: {
     "Authorization": "Bearer YOUR_API_KEY",
     "Content-Type": "application/json"
   }
   Body: {
     "fields": {
       "Name": "Jan Kowalski",
       "Email": "jan@example.com"
     }
   }
   ```
3. **Serwer (Airtable)**: Przetwarza żądanie i zapisuje dane
4. **Odpowiedź**: Airtable zwraca potwierdzenie
   ```json
   {
     "id": "rec123",
     "createdTime": "2025-11-15T10:00:00.000Z"
   }
   ```
5. **n8n**: Otrzymuje odpowiedź i kontynuuje workflow

## Krok 9. Typowe błędy i jak je rozwiązywać

### Błąd 401: Unauthorized
- **Przyczyna**: Nieprawidłowy lub brakujący klucz API
- **Rozwiązanie**: Sprawdź klucz API w ustawieniach węzła

### Błąd 404: Not Found
- **Przyczyna**: Nieprawidłowy endpoint lub URL
- **Rozwiązanie**: Sprawdź dokumentację API i poprawność URL

### Błąd 429: Too Many Requests
- **Przyczyna**: Przekroczony limit żądań (rate limiting)
- **Rozwiązanie**: Dodaj opóźnienia między żądaniami lub użyj wyższego planu API

### Błąd 500: Internal Server Error
- **Przyczyna**: Problem po stronie serwera API
- **Rozwiązanie**: Spróbuj ponownie później lub skontaktuj się z dostawcą API

## Krok 10. Rate Limiting i limity API

Większość API ma **limity** na liczbę żądań w określonym czasie:

### Przykłady limitów

- **OpenAI API**: Różne limity w zależności od planu (np. 500 żądań/minutę)
- **Airtable API**: 5 żądań na sekundę
- **Google Sheets API**: 100 żądań na 100 sekund na użytkownika

### Jak radzić sobie z limitami?

1. **Dodawaj opóźnienia** między żądaniami w n8n
2. **Używaj kolejki** do zarządzania żądaniami
3. **Cache'uj odpowiedzi** gdy to możliwe
4. **Monitoruj użycie** przez dashboard API

## Rozszerzenia i zaawansowane koncepcje

### Webhooks — odwrotna komunikacja

**Webhook** to sposób, w jaki serwer może **wysłać dane do Twojej aplikacji**, zamiast czekać na żądanie:

1. Rejestrujesz URL webhooka w serwisie
2. Gdy coś się dzieje (np. nowy email), serwis wysyła żądanie POST do Twojego URL
3. Twoja aplikacja (n8n) otrzymuje dane i wykonuje akcję

**Przykład**: Gdy ktoś wypełni formularz Google Forms, Google wyśle webhook do n8n z danymi.

### API Versioning

Wiele API ma **wersje** (np. `/v1/`, `/v2/`):
- Gdy API się zmienia, stara wersja nadal działa
- Nowe funkcje są w nowszych wersjach
- Zawsze sprawdzaj, którą wersję używasz

### RESTful Design Principles

Dobre API REST powinno:
- Używać rzeczowników w URL (nie czasowników)
- Używać odpowiednich metod HTTP
- Zwracać odpowiednie kody statusu HTTP
- Być stateless (każde żądanie jest niezależne)

## Ćwiczenia praktyczne

### Ćwiczenie 1: Zrozumienie struktury API

1. Otwórz dokumentację OpenAI API: https://platform.openai.com/docs/api-reference
2. Znajdź endpoint do generowania tekstu (Chat Completions)
3. Przeczytaj przykład żądania i odpowiedzi
4. Zidentyfikuj:
   - Jaki jest URL endpointu?
   - Jakie nagłówki są wymagane?
   - Jaki format danych jest używany?

### Ćwiczenie 2: Testowanie API w przeglądarce

1. Otwórz narzędzie do testowania API (np. https://httpie.io/app lub Postman)
2. Spróbuj wykonać proste żądanie GET do publicznego API:
   ```
   GET https://api.github.com/users/octocat
   ```
3. Obserwuj odpowiedź JSON
4. Zmień użytkownika w URL i zobacz różnicę

### Ćwiczenie 3: Analiza żądań API w n8n

1. Utwórz prosty workflow w n8n z węzłem HTTP Request
2. Skonfiguruj żądanie do publicznego API (np. https://jsonplaceholder.typicode.com/posts/1)
3. Uruchom workflow i sprawdź odpowiedź
4. Zmień metodę HTTP (GET, POST) i obserwuj różnice

### Ćwiczenie 4: Obsługa błędów API

1. Utwórz workflow, który celowo wywołuje błąd (np. nieprawidłowy URL)
2. Dodaj węzeł "If" do sprawdzania kodu statusu
3. Skonfiguruj różne ścieżki dla sukcesu i błędu
4. Dodaj powiadomienie o błędzie

## Projekt praktyczny: "API Explorer"

Stwórz prosty system, który eksploruje różne API i wyświetla dane w czytelny sposób.

### Wymagania projektu

1. **Komponent 1: Zbieracz danych**
   - Użyj 3-5 różnych publicznych API (np. pogoda, cytaty, fakty)
   - Zbierz dane z każdego API
   - Zapisz wyniki w strukturze JSON

2. **Komponent 2: Przetwarzanie**
   - Użyj LLM (OpenAI API) do podsumowania zebranych danych
   - Wygeneruj krótki raport z informacji

3. **Komponent 3: Zapis wyników**
   - Zapisz wyniki do Google Sheets lub Airtable
   - Dodaj timestamp do każdego wpisu

4. **Komponent 4: Automatyzacja**
   - Użyj wyzwalacza czasowego (Schedule Trigger)
   - Uruchamiaj zbieranie danych codziennie o określonej godzinie

### Rozszerzenia (opcjonalne)

- Dodaj webhook, który pozwala na ręczne uruchomienie
- Wyślij powiadomienie email/SMS z podsumowaniem
- Utwórz dashboard wizualizujący dane
- Dodaj obsługę błędów i retry logic

### Korzyści z projektu

- Praktyczne zrozumienie różnych typów API
- Doświadczenie w obsłudze błędów API
- Integracja wielu serwisów w jeden workflow
- Zrozumienie rate limiting i best practices

## Podsumowanie kluczowych pojęć

| Pojęcie | Definicja |
|---------|-----------|
| **API** | Interfejs umożliwiający komunikację między aplikacjami |
| **Klient** | Aplikacja wysyłająca żądania |
| **Serwer** | Aplikacja odpowiadająca na żądania |
| **HTTP** | Protokół komunikacji używany przez większość API |
| **JSON** | Format danych używany do wymiany informacji |
| **API Key** | Unikalny identyfikator do autoryzacji |
| **Endpoint** | Konkretny URL do konkretnej funkcji API |
| **Webhook** | Odwrotna komunikacja — serwer wysyła dane do klienta |
| **Rate Limiting** | Ograniczenia na liczbę żądań w określonym czasie |

## Linki do dokumentacji i zasobów

### Dokumentacja API (przykłady)

- **OpenAI API**: https://platform.openai.com/docs/api-reference
- **Airtable API**: https://airtable.com/api
- **Google Sheets API**: https://developers.google.com/sheets/api
- **Pinecone API**: https://docs.pinecone.io/
- **n8n HTTP Request**: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/

### Narzędzia do testowania API

- **Postman**: https://www.postman.com/ (najpopularniejsze)
- **HTTPie**: https://httpie.io/ (proste CLI)
- **Insomnia**: https://insomnia.rest/ (alternatywa dla Postman)
- **curl**: Wbudowane w terminal (linia poleceń)

### Materiały edukacyjne

- **REST API Tutorial**: https://restfulapi.net/
- **HTTP Status Codes**: https://httpstatuses.com/
- **JSON Tutorial**: https://www.json.org/json-en.html
- **API Design Best Practices**: https://restfulapi.net/

### Kursy i tutoriale

- **freeCodeCamp - APIs for Beginners**: https://www.freecodecamp.org/news/what-is-an-api-in-plain-english/
- **MDN Web Docs - HTTP**: https://developer.mozilla.org/en-US/docs/Web/HTTP
- **Real Python - Working with APIs**: https://realpython.com/python-api/

## Następne kroki

W kolejnych dniach będziemy:
- Budować pierwsze automatyzacje używające API
- Integrować różne serwisy przez API
- Tworzyć agentów AI komunikujących się z wieloma API jednocześnie
- Uczyć się obsługi błędów i zaawansowanych technik

**Pamiętaj**: Zrozumienie API jest fundamentem wszystkich automatyzacji i agentów AI. Jeśli coś jest niejasne, wróć do tego materiału — to kluczowa wiedza!

