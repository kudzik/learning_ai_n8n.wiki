# Dzień 2 — Automatyzacje, Automatyzacje AI i Agenci AI

Plan na dziś: od podstaw wyzwalacza i akcji po pełne organizacje agentów AI. Każdy krok jest gotowy do natychmiastowego przetestowania w n8n lub podobnym narzędziu.

## Krok 1. Fundamenty automatyzacji

1. **Definicja** — automatyzacja to wykorzystanie technologii do wykonania zadania bez ingerencji człowieka; minimalny zestaw: wyzwalacz + akcja.
2. **Przepływ bazowy** — formularz (wyzwalacz HTTP) → zapis do Airtable (akcja przez API). Testuj scenariusze success/error, aby upewnić się, że dane zawsze trafiają do bazy.
3. **Kaskada zdarzeń** — możesz łączyć kolejne akcje (np. Slack, CRM) lub inne wyzwalacze (harmonogram, webhook, e‑mail).

> **Pro tip:** od razu loguj payloady (z maskowaniem PII), aby śledzić błędy i optymalizować przepływ.

## Krok 2. Automatyzacje AI — LLM jako mózg

1. **Idea** — ten sam przepływ jak wyżej, ale między wyzwalaczem i akcją dodajemy LLM, który przetwarza dane kontekstowo (np. analiza sentymentu).
2. **Przykład** — formularz opinii → LLM GPT‑4o mini → zwrócone słowo („pozytywne/neutralne/negatywne”) zapisane w Google Sheets.
3. **Bezpieczeństwo** — limituj długość promptów, waliduj dane wejściowe, trzymaj klucze w `.env` i rotuj je co 90 dni.
4. **Optymalizacja kosztów** — testuj najpierw na modelach ekonomicznych (`gpt-4o-mini`, `claude-3-haiku`), produkcję przenieś na stabilne modele.

## Krok 3. Agenci AI — LLM z narzędziami

1. **Definicja robocza (Karpathy 2024)** — LLM + narzędzia (np. Gmail, Kalendarz, wyszukiwarka) = agent.
2. **Agent Telegram**  
   - Wyzwalacz: wiadomość Telegram.  
   - Mózg: LLM decyduje, z którego narzędzia skorzystać.  
   - Narzędzia: podsumowanie e‑maili, tworzenie wydarzeń, odpowiedzi zwrotne na Telegramie.  
3. **Agenci hierarchiczni** — agent nadrzędny (CEO) deleguje do podrzędnych przepływów (researcher, e‑mail, kalendarz). Każdy podrzędny może mieć własne narzędzia i własny LLM.
4. **Wywoływanie funkcji** — w praktyce każde narzędzie opisujemy schematem JSON (np. `send_email({to, subject, body})`). Waliduj odpowiedzi przy pomocy `jsonschema`/Pydantic.

## Krok 4. Architektura modułowa 2025‑11

| Warstwa | Narzędzia / API | Zastosowanie |
| --- | --- | --- |
| No-code automations | n8n, Zapier Interfaces, Make | Szybka orkiestracja wyzwalacz‑akcja |
| Agent frameworks | LangChain ReAct 0.3, CrewAI 0.27, Autogen 0.4 | Budowa agentów z pamięcią i narzędziami |
| Integracje | Airtable API v4, Google Workspace API v1, Slack Events API | Dostęp do danych i komunikacja |
| Obserwowalność | OpenTelemetry, Langfuse 2.0 | Śledzenie promptów, tokenów, błędów |

**Warianty wdrożenia**

1. *No-code-first* — wszystko w n8n; szybko wdraża się MVP.  
2. *Agent-centric* — definicja narzędzi w LangChain + integracje webhook → elastyczność agentów.  
3. *API-native* — własny backend (FastAPI) + orchestrator; pełna kontrola kosztów oraz wersjonowania.

## Krok 5. Teoria niezbędna do praktyki

1. **LLM jako komputer** — okno kontekstowe = RAM; im dłuższa rozmowa, tym większe zużycie tokenów.
2. **Tokeny i koszty** — planuj budżet: ~4 znaki = 1 token; rejestruj wykorzystanie per przepływ.
3. **Retry & backoff** — każda integracja z API musi mieć strategię ponownych prób (np. 3 próby, backoff wykładniczy).
4. **Human-in-the-loop** — dla krytycznych akcji (np. wysłanie umowy) dodaj ręczne zatwierdzenie w przepływie.

## Krok 6. Rozszerzenia i praktyczne scenariusze

- **Monitoring** — wysyłaj metryki do Grafany/Metabase; łatwiej wykryjesz błędy modeli.
- **Pamięć agentów** — używaj magazynów kontekstowych (Redis, Postgres) do przechowywania ważnych faktów pomiędzy rozmowami.
- **Integracje głosowe/wideo** — nowsze modele (GPT‑4o, Gemini 2.0) obsługują audio i obraz; możesz dodać kanał telefoniczny.

## Ćwiczenia praktyczne

1. Zbuduj prosty przepływ: Webhook → walidacja danych → zapis do Airtable. Dodaj testy dla pustych pól.
2. Rozszerz przepływ o LLM: na podstawie formularza wygeneruj odpowiedź e‑mail (draft) i sprawdź limit tokenów.
3. Utwórz agenta Telegram: dodaj dwa narzędzia (`summarize_email`, `create_calendar_event`) i loguj każde wywołanie.
4. Zaprojektuj strategię retry + alert Slack przy trzech błędach z rzędu.

## Projekt utrwalający — Concierge AI dla hotelu

- **Cel**: autonomiczny asystent obsługi gości.
- **Moduły**:  
  1. Formularz rezerwacji → n8n → Airtable.  
  2. Agent Telegram odpowiada na pytania gości, używając narzędzi: FAQ (RAG), kalendarz sprzątania, wysyłka e‑maili.  
  3. Raport dzienny: agent generuje podsumowanie zgłoszeń i koszt tokenów, wysyła do Slacka.
- **Walidacja**: testy end‑to‑end dla scenariuszy „nowa rezerwacja”, „zmiana pokoju”, „zapytanie o dostępność”.

## Materiały i dokumentacja

- [n8n Docs](https://docs.n8n.io/)
- [OpenAI Platform](https://platform.openai.com/docs/)
- [LangChain Python](https://python.langchain.com/)
- [Zapier AI Actions](https://docs.zapier.com/platform/home)
- [Google Workspace APIs](https://developers.google.com/workspace)

## Checklist walidacyjny dnia

- [x] Każda automatyzacja ma zdefiniowany wyzwalacz i akcję.  
- [x] Dodano LLM tam, gdzie potrzebna jest interpretacja (sentyment, podsumowanie).  
- [x] Każdy agent ma listę narzędzi i strategię fallback.  
- [x] Klucze API są izolowane per środowisko/projekt.  
- [x] Uwzględniono monitorowanie tokenów i błędów.
