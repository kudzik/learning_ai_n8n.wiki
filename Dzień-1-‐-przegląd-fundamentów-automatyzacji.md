# Dzień 1

Plan na dziś: krótki, iteracyjny przegląd fundamentów automatyzacji AI, aby w dalszych dniach szybciej przechodzić do praktyki.

## Krok 1. Czym są automatyzacje?

- Automatyzacja to łączenie zadań w powtarzalne przepływy sterowane danymi i zdarzeniami.
- W 2025 r. najlepszą praktyką jest projektowanie przepływów modułowych: każdy moduł ma jedno, jasno zdefiniowane wejście/wyjście.
- **Walidacja**: przed wdrożeniem zrób testowe wykonanie dla co najmniej trzech scenariuszy (sukces, brak danych, błędne dane).

## Krok 2. Automaty AI vs. Agenci AI

- Automaty AI: deterministyczne przepływy (np. Zapier → Slack). Idealne do powtarzalnych procesów biznesowych.
- Agenci AI: komponent decyzyjny LLM decyduje, które narzędzia wywołać. Dobrze wpisuje się w dynamiczne zadania (obsługa klienta, badania).
- **Uwaga**: łącząc oba podejścia, zyskujemy stabilność automatu i elastyczność agenta.

## Krok 3. Ekosystem narzędzi (2025-11)

| Warstwa | Narzędzia | Zastosowanie |
| --- | --- | --- |
| No-code automations | Zapier, Make, n8n Cloud | Szybkie prototypowanie |
| Agent frameworks | LangChain ReAct, CrewAI, Autogen 0.4 | Sterowanie LLM i narzędziami |
| Low-code orchestration | FlowwiseAI, OpenAI Workflows | Monitorowanie i wersjonowanie promptów |

- **Warianty wdrożenia**:
  1. **No-code-first** – start w Zapierze, później rozszerzenie o webhooki.
  2. **Agent-centric** – najpierw definicja narzędzi agenta, dopiero potem automatyzacja integracji.
  3. **API-native** – od razu kod w Pythonie (FastAPI + orchestrator), pełna kontrola kosztów.

## Krok 4. API od podstaw

- API = interfejs, dzięki któremu automaty i agenci wymieniają dane z usługami.
- W 2025 r. większość API = REST + JSON + OAuth2/klucze.
- Kluczowe pojęcia: endpoint, metoda HTTP, payload, rate limit.
- **Walidacja**: loguj każde żądanie i odpowiedź (maskując wrażliwe dane), aby móc odtworzyć błędy.

## Krok 5. LLM jako mózg przepływu

- LLM (np. GPT-4.1, GPT-4o mini, Claude 3.5) analizuje kontekst i wybiera akcje.
- **Tokeny**: jednostka rozliczeniowa; planując koszt, licz 4 znaki ≈ 1 token.
- **Modele testowe vs. produkcyjne**: modele z dopiskiem `preview` traktuj tylko jako sandbox (częstsze zmiany API).
- **Optymalizacja**: stosuj krótkie system prompt + bufory pamięci; ogranicz długość historii rozmowy do absolutnie potrzebnej liczby kroków.

## Krok 6. Zarządzanie projektami i kluczami API

- Każdy projekt = osobny klucz API + osobne środowisko `.env`.
- Rotuj klucze co 90 dni i ogranicz ich uprawnienia (scopes).
- Przechowuj sekrety w menedżerze (np. 1Password Secrets Automation, Doppler).

## Krok 7. Wywoływanie funkcji (function calling)

- Funkcja = opis narzędzia, które agent może wywołać wraz ze schematem JSON.
- Projektuj funkcje granularnie (np. `create_support_ticket`, `lookup_customer`).
- **Weryfikacja**: po każdej odpowiedzi modelu sprawdź, czy JSON spełnia schemat (użyj `jsonschema` lub Pydantic).

## Krok 8. Wektory, embeddingi i RAG

- Embedding = reprezentacja tekstu w przestrzeni liczb, potrzebna do wyszukiwania semantycznego.
- Popularne bazy: Pinecone, Weaviate, ChromaDB, PGVector (Postgres 16).
- Pipeline RAG:
  1. Tworzenie embeddingów (np. `text-embedding-3-large`).
  2. Magazynowanie w bazie wektorowej z metadanymi.
  3. Retrieval + budowa promptu dla LLM.
- **Optymalizacja**: wprowadz wersjonowanie embeddingów, aby móc je regenerować bez zatrzymania usługi.

## Rozszerzenia i dobre praktyki

1. **Obserwowalność** – integruj OpenTelemetry, aby mierzyć latency i koszty tokenów.
2. **Fallbacki** – gdy LLM zwróci błąd, przełącz się na prostszy workflow (if/else).
3. **Bezpieczeństwo** – waliduj dane wejściowe przed przekazaniem ich do API/LLM (sanitize URL, sprawdź rozmiar plików).

## Ćwiczenia praktyczne

1. Opisz własny proces biznesowy i rozbij go na moduły automatyzacji + decyzje agenta.
2. Skonfiguruj w n8n prosty przepływ: webhook → OpenAI GPT-4o mini → Slack DM.
3. Zbuduj minimalne API w FastAPI, które przyjmuje prompt i licznik tokenów, a w odpowiedzi zwraca koszt (w oparciu o aktualny cennik OpenAI).
4. Stwórz mały RAG: plik `.md` → embeddingi → zapytanie użytkownika → odpowiedź LLM z cytatami.

## Projekt utrwalający

- **Asystent badań rynkowych**:
  - Wejście: zapytania o firmy/produkty.
  - Kroki: pobierz dane z API (SerpAPI, Crunchbase), oblicz embeddingi, poproś LLM o streszczenie i rekomendację kolejnych działań.
  - Rozszerzenie: logi kosztów tokenów + dashboard w Metabase.

## Materiały do dalszej nauki

- [OpenAI Platform Docs](https://platform.openai.com/docs)
- [LangChain 0.3 Documentation](https://python.langchain.com/)
- [n8n Function Calling Guide](https://docs.n8n.io)
- [Vector Databases Landscape 2025](https://www.pinecone.io/learn/)

## Walidacja i możliwe ryzyka

- Upewnij się, że każdy moduł automatyzacji ma testy jednostkowe (mock API).
- Monitoruj koszty tokenów już od etapu testów A/B.
- Zaplanuj politykę retry + backoff dla wszystkich zewnętrznych API.
