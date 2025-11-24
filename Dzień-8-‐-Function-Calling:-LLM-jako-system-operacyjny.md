# Dzień 8 — Function Calling: LLM jako system operacyjny

## Wprowadzenie

W poprzednich dniach poznałeś, jak działają LLM i test-time computation. Teraz poznasz **function calling** (wywoływanie funkcji) — jedną z najważniejszych funkcji dla agentów AI. Function calling pozwala LLM używać zewnętrznych narzędzi, co sprawia, że agenci AI mogą robić znacznie więcej niż tylko generować tekst. To fundament, na którym budujemy prawdziwych agentów AI.

## Krok 1. Czym jest function calling?

### Podstawowa definicja

**Function calling** (wywoływanie funkcji) to mechanizm, który pozwala LLM **wywoływać zewnętrzne narzędzia i funkcje** podczas generowania odpowiedzi. Zamiast polegać tylko na swojej wiedzy, model może używać specjalistycznych narzędzi do wykonywania zadań.

### Prosta analogia: System operacyjny

**Andrew Karpathy** (były dyrektor AI w Tesla) porównuje LLM z function calling do **systemu operacyjnego**:

- **LLM** = System operacyjny (mózg)
- **Context Window** = RAM (pamięć krótkotrwała)
- **Function Calling** = Programy i narzędzia (kalkulator, przeglądarka, itp.)
- **RAG/Vector DB** = Dysk (pamięć długoterminowa)

### Dlaczego function calling jest potrzebne?

**Ograniczenia samego LLM:**

- ❌ **Nie jest dobry w matematyce** — może się mylić w obliczeniach
- ❌ **Nie może tworzyć obrazów** — generuje tylko tekst
- ❌ **Nie ma dostępu do aktualnych danych** — trenowany na starych danych
- ❌ **Nie może wykonywać akcji** — nie może wysłać emaila, zapisać do bazy danych

**Rozwiązanie: Function Calling**

- ✅ **Kalkulator** — dokładne obliczenia matematyczne
- ✅ **Modele dyfuzyjne** — generowanie obrazów, wideo, audio
- ✅ **Przeglądarka internetowa** — dostęp do aktualnych informacji
- ✅ **API różnych serwisów** — Gmail, Kalendarz, Airtable, itp.
- ✅ **Python interpreter** — wykonywanie kodu, tworzenie wykresów

---

## Krok 2. Jak działa function calling?

### Proces function calling

**Krok 1: LLM analizuje pytanie**

```text
Użytkownik: "Ile to jest 88 × 88 ÷ 2?"
```

**Krok 2: LLM decyduje, że potrzebuje kalkulatora**

```text
LLM myśli: "To obliczenie matematyczne. Powinienem użyć kalkulatora."
```

**Krok 3: LLM wywołuje funkcję**

```text
Function Call: calculator(88 * 88 / 2)
```

**Krok 4: Funkcja zwraca wynik**

```text
Wynik: 3872
```

**Krok 5: LLM formułuje odpowiedź**

```text
LLM: "Wynik to 3872. Obliczenia: 88 × 88 = 7744, następnie 7744 ÷ 2 = 3872."
```

### Przykład w praktyce

**Bez function calling:**

```text
Użytkownik: "Ile to jest 88 × 88 ÷ 2?"
LLM: "Wynik to około 3872" (może być błędne)
```

**Z function calling:**

```text
Użytkownik: "Ile to jest 88 × 88 ÷ 2?"
LLM → Kalkulator: 88 × 88 ÷ 2
Kalkulator: 3872
LLM: "Wynik to 3872" (zawsze poprawne)
```

---

## Krok 3. Typy narzędzi (Tools/Functions)

### 1. Kalkulator

**Zastosowanie:**

- Dokładne obliczenia matematyczne
- Unikanie błędów w matematyce

**Przykład:**

```text
Pytanie: "Oblicz: 17 × 9 ÷ 3"
Function Call: calculator("17 * 9 / 3")
Wynik: 51
```

### 2. Przeglądarka internetowa (Web Browser)

**Zastosowanie:**

- Dostęp do aktualnych informacji
- Wyszukiwanie w internecie
- Sprawdzanie aktualnych wydarzeń

**Przykład:**

```text
Pytanie: "Jaka jest aktualna cena Bitcoina?"
Function Call: web_search("Bitcoin price today")
Wynik: "Bitcoin kosztuje $45,000"
```

**Analogia:** Sieć Ethernet — połączenie z internetem

### 3. Modele dyfuzyjne (Image/Video/Audio Generation)

**Zastosowanie:**

- Generowanie obrazów (DALL-E, Midjourney)
- Generowanie wideo
- Generowanie audio/muzyki

**Przykład:**

```text
Pytanie: "Stwórz obraz psa w stylu Van Gogha"
Function Call: generate_image("dog in Van Gogh style")
Wynik: [Obraz]
```

### 4. Python Interpreter

**Zastosowanie:**

- Wykonywanie kodu Python
- Tworzenie wykresów
- Analiza danych
- Manipulacja plikami

**Przykład:**

```text
Pytanie: "Stwórz wykres funkcji y = x²"
Function Call: python_execute("import matplotlib.pyplot as plt; ...")
Wynik: [Wykres]
```

### 5. API różnych serwisów

**Przykłady:**

- **Gmail API** — wysyłanie, odbieranie emaili
- **Kalendarz API** — sprawdzanie, dodawanie wydarzeń
- **Airtable API** — zapisywanie, odczytywanie danych
- **Google Sheets API** — manipulacja arkuszami
- **Slack API** — wysyłanie wiadomości
- **Twitter API** — publikowanie tweetów

**Przykład:**

```text
Pytanie: "Wyślij email do Ani z zaproszeniem na urodziny"
Function Call: gmail_send(to="ania@example.com", subject="Zaproszenie", ...)
Wynik: Email wysłany
```

### 6. Bazy danych wektorowe (Vector Databases)

**Zastosowanie:**

- Przechowywanie wiedzy (RAG)
- Pamięć długoterminowa dla LLM
- Wyszukiwanie podobnych dokumentów

**Analogia:** Dysk twardy — pamięć długoterminowa

**Omówimy to szczegółowo w następnym dniu (RAG)**

---

## Krok 4. Function calling w agentach AI

### Przykład: Agent AI z wieloma narzędziami

**Agent AI może mieć dostęp do:**

1. **Gmail** — wysyłanie i odbieranie emaili
2. **Kalendarz** — sprawdzanie i dodawanie wydarzeń
3. **Kalkulator** — obliczenia matematyczne
4. **Przeglądarka** — wyszukiwanie informacji
5. **Airtable** — zapisywanie danych

**Przykładowa rozmowa:**

```text
Użytkownik: "Sprawdź moje emaile i podsumuj najważniejsze"
Agent → Gmail API: Pobierz ostatnie emaile
Gmail: [Lista emaili]
Agent → LLM: Podsumuj te emaile
LLM: "Masz 3 ważne emaile: ..."
```

**Dodawanie nowych narzędzi:**

W n8n (i innych platformach) możesz łatwo dodać nowe narzędzia:

1. Kliknij **"+"** (dodaj narzędzie)
2. Wybierz narzędzie (np. Kalkulator)
3. Agent automatycznie użyje go, gdy będzie potrzebny

---

## Krok 5. Które modele obsługują function calling?

### Modele OpenAI (2025)

**Obsługują function calling (rekomendowane do agentów AI):**

- ✅ **GPT-5** (wszystkie wersje)
- ✅ **GPT-5.1 Instant** (najnowszy — listopad 2025)
- ✅ **GPT-5 mini** (rekomendowany dla większości zastosowań)
- ✅ **GPT-5 nano** (najtańszy, idealny do nauki)
- ✅ **GPT-4** (wszystkie wersje — starsze, ale nadal działają)
- ✅ **GPT-3.5 Turbo** (starszy, ale nadal działa)

**Mają ograniczone wsparcie lub NIE obsługują:**

- ⚠️ **GPT-5.1 Thinking** — może mieć ograniczone wsparcie (skupiony na test-time computation)
- ❌ **o1, o1-mini** (modele reasoning — mają ograniczone wsparcie dla function calling)

**Rekomendacja:** Dla agentów AI używaj **GPT-5.1 Instant** lub **GPT-5 mini** — oba mają pełne wsparcie dla function calling.

### Modele innych dostawców (2025)

**Obsługują function calling:**

- ✅ **Claude 3.5 Sonnet** (Anthropic) — doskonałe wsparcie
- ✅ **Claude 3.7 Sonnet** (Anthropic — najnowszy, jeśli dostępny)
- ✅ **Gemini 1.5 Pro** (Google) — pełne wsparcie
- ✅ **Gemini 2.0** (Google — najnowszy, jeśli dostępny)
- ✅ **Llama 3.1/3.2** (Meta) — wliczone w cenę
- ✅ **Command R+** (Cohere) — model na Hugging Face z wbudowanymi narzędziami

**Mają problemy lub ograniczone wsparcie:**

- ⚠️ **DeepSeek** — może mieć problemy z function calling
- ⚠️ Niektóre modele open source — sprawdź dokumentację przed użyciem

### Jak sprawdzić, czy model obsługuje function calling?

**Sprawdź dokumentację:**

- OpenAI: <https://platform.openai.com/docs/guides/function-calling>
- Anthropic: <https://docs.anthropic.com/claude/docs/functions>
- Google: <https://ai.google.dev/docs/function_calling>

**Zawsze sprawdzaj dokumentację przed użyciem!**

---

## Krok 6. Multi-Agent Systems: LLM komunikują się ze sobą

### Koncepcja organizacji agentów

**Andrew Karpathy** opisuje możliwość tworzenia **organizacji agentów AI**, gdzie różne LLM pełnią różne role:

### Przykład organizacji

**CEO (Główny Agent):**

- Koordynuje całą organizację
- Decyduje, który agent powinien wykonać zadanie
- Może wywoływać funkcje i komunikować się z innymi agentami

**Pracownicy (Specjalistyczni Agenci):**

- **CFO** (Chief Financial Officer) — finanse, budżety
- **CTO** (Chief Technology Officer) — technologia, kodowanie
- **COO** (Chief Operating Officer) — operacje, procesy
- **General Counsel** — prawo, compliance
- **Chief Security Officer** — bezpieczeństwo
- **VP Engineering** — inżynieria
- **Chief Scientist** — badania naukowe

### Jak to działa?

**Przykład workflow:**

```text
Użytkownik: "Przygotuj raport finansowy i sprawdź bezpieczeństwo systemu"

CEO Agent:
  ↓
Zadanie 1 → CFO Agent: "Przygotuj raport finansowy"
Zadanie 2 → CSO Agent: "Sprawdź bezpieczeństwo systemu"
  ↓
CFO Agent → Function Call: Pobierz dane z systemu księgowego
CSO Agent → Function Call: Przeskanuj system pod kątem zagrożeń
  ↓
CFO Agent → CEO: "Raport gotowy"
CSO Agent → CEO: "System bezpieczny"
  ↓
CEO Agent → Użytkownik: "Raport finansowy gotowy, system bezpieczny"
```

### Każdy agent może mieć własne narzędzia

**CFO Agent:**

- Kalkulator
- System księgowy (API)
- Excel/Google Sheets

**CTO Agent:**

- Python interpreter
- GitHub API
- Narzędzia do testowania

**CSO Agent:**

- Narzędzia bezpieczeństwa
- Systemy monitoringu
- Bazy danych zagrożeń

---

## Krok 7. RAG jako "dysk" dla LLM

### Problem: Ograniczone okno kontekstowe

**Wszystkie LLM mają ograniczone okno kontekstowe (2025):**

- **GPT-5**: 128,000 tokenów
- **GPT-5.1**: Sprawdź aktualne limity w dokumentacji
- **Claude 3.5 Sonnet**: 200,000 tokenów
- **Claude 3.7 Sonnet**: Sprawdź aktualne limity (jeśli dostępny)
- **Gemini 1.5 Pro**: 1-2 miliony tokenów (największe dostępne)
- **Gemini 2.0**: Sprawdź aktualne limity (jeśli dostępny)

Ale to nadal **ograniczone** dla bardzo długich dokumentów i długoterminowej pamięci.

**Problem:**

- Model **zapomina** wcześniejsze rozmowy
- Nie ma dostępu do **własnej wiedzy biznesowej**
- Nie może przeczytać **długich dokumentów**

### Rozwiązanie: RAG (Retrieval Augmented Generation)

**RAG = "Dysk twardy" dla LLM**

**Jak to działa:**

1. **Przechowujesz dokumenty** w bazie danych wektorowej
2. **Gdy LLM potrzebuje informacji**, wyszukuje w bazie
3. **Pobiera relevantne fragmenty** i używa ich w kontekście
4. **Generuje odpowiedź** na podstawie znalezionych informacji

**Przykład:**

```text
Użytkownik: "Jakie są nasze polityki zwrotów?"

LLM → Vector DB: Wyszukaj "polityki zwrotów"
Vector DB: [Fragmenty dokumentów o politykach zwrotów]
LLM: "Zgodnie z naszą polityką, zwroty są możliwe w ciągu 30 dni..."
```

**Omówimy to szczegółowo w następnym dniu!**

---

## Krok 8. Praktyczne przykłady function calling

### Przykład 1: Kalkulator

**Bez function calling:**

```text
Pytanie: "Ile to jest 1234 × 5678?"
LLM: "Wynik to około 7,000,000" (może być błędne)
```

**Z function calling:**

```text
Pytanie: "Ile to jest 1234 × 5678?"
LLM → Calculator: 1234 * 5678
Calculator: 7,006,652
LLM: "Wynik to 7,006,652" (zawsze poprawne)
```

### Przykład 2: Przeglądarka internetowa

**Bez function calling:**

```text
Pytanie: "Jaka jest aktualna pogoda w Warszawie?"
LLM: "Nie mam dostępu do aktualnych danych pogodowych" (trenowany na starych danych)
```

**Z function calling:**

```text
Pytanie: "Jaka jest aktualna pogoda w Warszawie?"
LLM → Web Browser: Wyszukaj "pogoda Warszawa"
Web Browser: "20°C, słonecznie"
LLM: "Aktualna pogoda w Warszawie: 20°C, słonecznie"
```

### Przykład 3: Gmail API

**Bez function calling:**

```text
Pytanie: "Wyślij email do klienta"
LLM: "Nie mogę wysłać emaila, jestem tylko modelem językowym"
```

**Z function calling:**

```text
Pytanie: "Wyślij email do klienta z podsumowaniem projektu"
LLM → Gmail API: Wyślij email
Gmail API: Email wysłany
LLM: "Email został wysłany do klienta"
```

### Przykład 4: Python Interpreter

**Bez function calling:**

```text
Pytanie: "Stwórz wykres funkcji y = sin(x)"
LLM: "Oto kod Python do stworzenia wykresu: [kod]" (tylko kod, nie wykres)
```

**Z function calling:**

```text
Pytanie: "Stwórz wykres funkcji y = sin(x)"
LLM → Python: Wykonaj kod matplotlib
Python: [Generuje wykres]
LLM: "Oto wykres funkcji sin(x): [wykres]"
```

---

## Krok 9. Function calling w różnych frameworkach

### n8n

**Jak działa:**

- Węzły LLM mogą wywoływać inne węzły jako funkcje
- Możesz łatwo dodawać nowe narzędzia
- Wizualny interfejs do zarządzania narzędziami

**Przykład:**

```text
Workflow:
1. LLM Node (OpenAI GPT-5.1 Instant lub GPT-5 mini)
2. Kalkulator Node (dostępny jako funkcja)
3. Gmail Node (dostępny jako funkcja)
4. Airtable Node (dostępny jako funkcja)
```

### LangChain

**Jak działa:**

- Definiujesz narzędzia jako funkcje Python
- LangChain automatycznie przekazuje je do LLM
- LLM decyduje, kiedy użyć którego narzędzia

**Przykład:**

```python
tools = [
    CalculatorTool(),
    WebSearchTool(),
    GmailTool()
]
agent = create_agent(llm, tools)
```

### CrewAI

**Jak działa:**

- Każdy agent może mieć własne narzędzia
- Agenci mogą komunikować się ze sobą
- Każdy agent specjalizuje się w innych zadaniach

---

## Rozszerzenia i zaawansowane koncepcje

### Chain of Function Calls

LLM może wywołać **wiele funkcji w sekwencji**:

**Przykład:**

```text
Pytanie: "Sprawdź pogodę w Warszawie i wyślij email z informacją"

1. LLM → Web Browser: "Pogoda Warszawa"
2. Web Browser → LLM: "20°C, słonecznie"
3. LLM → Gmail: "Wyślij email: Pogoda w Warszawie: 20°C, słonecznie"
4. Gmail → LLM: "Email wysłany"
5. LLM → Użytkownik: "Sprawdziłem pogodę i wysłałem email"
```

### Conditional Function Calling

LLM może **warunkowo** wywoływać funkcje:

**Przykład:**

```text
Pytanie: "Jeśli cena Bitcoina spadnie poniżej $40,000, wyślij mi alert"

LLM → Web Browser: "Sprawdź cenę Bitcoina"
Web Browser: "$39,500"
LLM (warunek spełniony) → Email: "Wyślij alert: Bitcoin spadł poniżej $40,000"
```

### Error Handling

**Co się dzieje, gdy funkcja się nie powiedzie?**

1. LLM otrzymuje błąd
2. Może spróbować ponownie
3. Może użyć alternatywnej funkcji
4. Może poinformować użytkownika o błędzie

**Przykład:**

```text
LLM → Gmail API: "Wyślij email"
Gmail API: Error 500 (serwer niedostępny)
LLM → Użytkownik: "Nie udało się wysłać emaila. Spróbuj ponownie za chwilę."
```

---

## Ćwiczenia praktyczne

### Ćwiczenie 1: Zrozumienie function calling

1. Otwórz ChatGPT z dostępem do narzędzi (ChatGPT Plus)
2. Zadaj pytanie wymagające obliczeń: "Ile to jest 123 × 456?"
3. Obserwuj, czy ChatGPT używa kalkulatora
4. Zadaj pytanie o aktualne wydarzenia: "Jaka jest aktualna cena Bitcoina?"
5. Obserwuj, czy ChatGPT używa przeglądarki

### Ćwiczenie 2: Eksploracja narzędzi w n8n

1. Otwórz n8n
2. Utwórz prosty workflow z węzłem OpenAI
3. Wybierz model: **GPT-5.1 Instant** lub **GPT-5 mini** (oba obsługują function calling)
4. Dodaj dostępne narzędzia:
   - Kalkulator
   - HTTP Request (jako przeglądarka)
5. Przetestuj, czy agent używa narzędzi
6. Sprawdź logi, aby zobaczyć, kiedy i jak narzędzia są wywoływane

### Ćwiczenie 3: Porównanie z i bez function calling

1. Zadaj to samo pytanie matematyczne:
   - Modelowi bez function calling
   - Modelowi z function calling
2. Porównaj:
   - Dokładność odpowiedzi
   - Szybkość
   - Przejrzystość

### Ćwiczenie 4: Multi-agent system (konceptualne)

1. Zaprojektuj prostą organizację agentów:
   - CEO Agent
   - 2-3 specjalistycznych agentów
2. Określ, jakie narzędzia każdy agent powinien mieć
3. Zaprojektuj workflow komunikacji między agentami

### Ćwiczenie 5: Sprawdzanie dokumentacji

1. Sprawdź aktualną dokumentację różnych modeli (2025):
   - OpenAI: <https://platform.openai.com/docs/guides/function-calling>
   - OpenAI Pricing: <https://openai.com/pl-PL/api/pricing/>
   - Anthropic: <https://docs.anthropic.com/claude/docs/functions>
   - Google: <https://ai.google.dev/docs/function_calling>
2. Zidentyfikuj:
   - Które modele obsługują function calling (szczególnie GPT-5.1 Instant)
   - Jakie są różnice w implementacji między dostawcami
   - Przykłady użycia dla najnowszych modeli
   - Aktualne ceny i limity

---

## Projekt praktyczny: "Inteligentny Asystent z Narzędziami"

Stwórz agenta AI, który używa różnych narzędzi do wykonywania zadań.

### Wymagania projektu

1. **Komponent 1: Agent z podstawowymi narzędziami**
   - Kalkulator
   - Przeglądarka internetowa (HTTP Request)
   - Zegar/czas

2. **Komponent 2: Integracja z API**
   - Gmail API (lub SendGrid) — wysyłanie emaili
   - Kalendarz API (Google Calendar) — sprawdzanie wydarzeń
   - Airtable/Google Sheets — zapisywanie danych

3. **Komponent 3: Inteligentne wybieranie narzędzi**
   - Agent automatycznie decyduje, które narzędzie użyć
   - Obsługa błędów (gdy narzędzie nie działa)
   - Fallback do alternatywnych narzędzi

4. **Komponent 4: Logowanie i monitoring**
   - Zapisuj, które narzędzia były używane
   - Śledź sukcesy i błędy
   - Dashboard z statystykami

### Przykładowe zadania dla agenta

- "Sprawdź pogodę i wyślij mi email z informacją"
- "Oblicz budżet projektu i zapisz do Airtable"
- "Sprawdź moje wydarzenia na dziś i przypomnij mi o nich"
- "Wyszukaj informacje o [temat] i przygotuj podsumowanie"

### Rozszerzenia (opcjonalne)

- Multi-agent system (CEO + pracownicy)
- Integracja z RAG (pamięć długoterminowa)
- Automatyczne uczenie się z błędów
- Dashboard wizualizujący użycie narzędzi

### Korzyści z projektu

- Praktyczne zrozumienie function calling
- Doświadczenie w integracji różnych API
- Budowanie prawdziwego agenta AI
- Narzędzie do codziennego użytku

---

## Podsumowanie kluczowych pojęć

| Pojęcie | Definicja |
|---------|-----------|
| **Function Calling** | Mechanizm pozwalający LLM wywoływać zewnętrzne narzędzia |
| **Tool/Function** | Zewnętrzne narzędzie, które LLM może wywołać (kalkulator, API, itp.) |
| **System operacyjny** | Analogia: LLM z function calling = system operacyjny |
| **Context Window** | Analogia: RAM — pamięć krótkotrwała LLM |
| **RAG** | Analogia: Dysk — pamięć długoterminowa LLM (omówimy następnego dnia) |
| **Multi-Agent System** | System wielu agentów AI komunikujących się ze sobą |
| **Chain of Function Calls** | Sekwencja wywołań funkcji w celu wykonania złożonego zadania |

---

## Linki do dokumentacji i zasobów

### Dokumentacja function calling (2025)

- **OpenAI Function Calling**: <https://platform.openai.com/docs/guides/function-calling>
- **OpenAI API Pricing**: <https://openai.com/pl-PL/api/pricing/>
- **OpenAI GPT-5.1**: <https://openai.com/pl-PL/index/introducing-gpt-5-1/>
- **Anthropic Functions**: <https://docs.anthropic.com/claude/docs/functions>
- **Google Function Calling**: <https://ai.google.dev/docs/function_calling>
- **LangChain Tools**: <https://python.langchain.com/docs/modules/tools/>

### Materiały edukacyjne

- **Andrew Karpathy - LLM OS**: Sprawdź jego wykłady i tweety
- **Function Calling Explained**: Przeszukaj blogi AI
- **Building AI Agents**: Tutoriale na YouTube

### Narzędzia i frameworki

- **n8n**: <https://n8n.io> (wizualny interfejs)
- **LangChain**: <https://www.langchain.com> (Python framework)
- **CrewAI**: <https://www.crewai.com> (multi-agent framework)
- **Hugging Face**: <https://huggingface.co> (modele z narzędziami)

### Przykłady i tutoriale

- **OpenAI Function Calling Examples**: <https://platform.openai.com/docs/guides/function-calling/examples>
- **LangChain Agents Tutorial**: <https://python.langchain.com/docs/modules/agents/>
- **n8n AI Workflows**: Sprawdź przykłady w dokumentacji n8n

---

## Następne kroki

W kolejnych dniach będziemy:

- Uczyć się **RAG (Retrieval Augmented Generation)** — pamięć długoterminowa dla LLM
- Poznawać **embeddings** i **wektorowe bazy danych**
- Budować agentów AI z pamięcią długoterminową
- Integrować RAG z function calling

**Pamiętaj**:

- Function calling to **fundament agentów AI**
- Bez function calling LLM jest tylko generatorem tekstu
- Z function calling LLM staje się **prawdziwym asystentem**, który może wykonywać akcje
- **Większość agentów AI potrzebuje function calling** — sprawdź, czy Twój model to obsługuje
- **Rekomendowane modele do agentów AI (2025):**
  - **GPT-5.1 Instant** — najnowszy, pełne wsparcie function calling
  - **GPT-5 mini** — najlepszy stosunek jakości do ceny
  - **GPT-5 nano** — najtańszy, idealny do nauki
- **NIE używaj GPT-5.1 Thinking** do agentów AI — skupiony na test-time computation, ma ograniczone wsparcie dla function calling
