# Dzień 5 — Czym jest LLM? Jak działa mózg agentów AI

## Wprowadzenie

Wszystkie agenci AI i automatyzacje AI mają **mózg** — jest nim **LLM (Large Language Model)**. W tym dniu nauczysz się, czym dokładnie jest LLM, jak działa, jak jest trenowany i dlaczego zrozumienie tokenów jest kluczowe dla pracy z agentami AI. To fundament, który pozwoli Ci lepiej zrozumieć i optymalizować swoje automatyzacje.

## Krok 1. Czym jest LLM?

**LLM (Large Language Model)** to duży model językowy — system sztucznej inteligencji, który został wytrenowany na ogromnych ilościach tekstu, aby rozumieć i generować tekst w sposób podobny do człowieka.

### Przykłady popularnych LLM

- **GPT-5** (OpenAI) — ChatGPT
- **Claude** (Anthropic) — Claude AI
- **Gemini 3** (Google) — Google Bard
- **Llama 2/3** (Meta) — open-source
- **DeepSeek** — open-source
- **Qwen** (Alibaba) — open-source
- **Grok** (xAI) — model Elona Muska

### Prosta analogia: Biblioteka vs. Bibliotekarz

- **Biblioteka** = ogromna baza danych tekstów (10 TB tekstu)
- **Bibliotekarz** = LLM, który nauczył się z tej biblioteki
- **Pytanie** = Twoje zapytanie do LLM
- **Odpowiedź** = to, co LLM "pamięta" z biblioteki i generuje na podstawie wzorców

LLM nie "pamięta" dokładnie tekstów, ale nauczył się **wzorców językowych** i **relacji między słowami**, co pozwala mu generować sensowne odpowiedzi.

---

## Krok 2. Architektura LLM: Dwa pliki

LLM składa się z **dwóch głównych plików**:

### Plik 1: Plik parametrów (Model Weights)

**Co to jest?**

- Ogromny plik zawierający **miliardy parametrów** (liczb)
- Przykład: Llama 2 70B ma **70 miliardów parametrów**
- Rozmiar pliku: około **140 GB** (dla Llama 2 70B)

**Jak powstaje?**

- Trenuje się na **10 terabajtach tekstu** z całego internetu
- Tekst jest "kompresowany" do pliku parametrów
- Analogia: jak plik ZIP — kompresuje 10 TB tekstu do 140 GB pliku

**Co zawiera?**

- Wzorce językowe
- Relacje między słowami
- Kontekst i znaczenia
- Wszystko, czego model nauczył się z danych treningowych

### Plik 2: Plik uruchomieniowy (Inference Code)

**Co to jest?**

- Kod (zwykle w **C** lub **Pythonie**)
- Około **500 linii kodu**
- Odpowiedzialny za uruchomienie pliku parametrów

**Co robi?**

- Wczytuje plik parametrów
- Przetwarza Twoje pytanie
- Wykonuje obliczenia na parametrach
- Generuje odpowiedź

### Prosty przykład

```
Twoje pytanie: "Co powinienem dzisiaj zjeść?"
    ↓
Plik uruchomieniowy wczytuje plik parametrów
    ↓
Wykonuje obliczenia na 70 miliardach parametrów
    ↓
Generuje odpowiedź: "Możesz zjeść stek"
```

---

## Krok 3. Proces treningu LLM: Trzy fazy

LLM przechodzi przez **trzy fazy treningu**, zanim będzie gotowy do użycia:

### Faza 1: Pre-training (Szkolenie wstępne)

**Co się dzieje?**

- Model trenuje się na **10 terabajtach tekstu** z całego internetu
- Uczy się wzorców językowych, gramatyki, faktów
- Wymaga **ogromnej mocy GPU** (setki/tysiące procesorów graficznych)
- Najdroższa faza (koszt: miliony dolarów)

**Przykład:**

```
Tekst: "Kot siedzi na macie. Pies biega w ogrodzie."
Model uczy się:
- "Kot" i "pies" to zwierzęta
- "Siedzi" i "biega" to czasowniki
- Struktura zdań w języku polskim
```

**Wynik:**

- Model może "halucynować" (generować) tekst na podstawie wzorców
- Ale odpowiedzi mogą być nieprecyzyjne lub nieodpowiednie

### Faza 2: Fine-tuning (Precyzyjne dostrojenie)

**Co się dzieje?**

- Model otrzymuje **100 000 przykładów** pytań i odpowiedzi
- Uczy się, **jak ludzie chcą otrzymywać odpowiedzi**
- Wymaga **mniej GPU** niż pre-training
- Tańsza faza (ale nadal kosztowna)

**Przykład:**

```
Pytanie: "Co powinienem dzisiaj zjeść?"
Dobra odpowiedź: "Możesz zjeść stek z warzywami"
Zła odpowiedź: "Jedz cokolwiek" (zbyt ogólna)

Model uczy się: odpowiadać konkretnie i pomocnie
```

**Wynik:**

- Model lepiej rozumie intencje użytkowników
- Generuje bardziej użyteczne odpowiedzi
- Lepiej formatuje odpowiedzi

### Faza 3: Reinforcement Learning (Uczenie ze wzmocnieniem)

**Co się dzieje?**

- Model otrzymuje pytania i generuje odpowiedzi
- **Ludzie oceniają** odpowiedzi (kciuk w górę/dół, jak w ChatGPT)
- Model uczy się z tych ocen
- Najtańsza faza (wymaga tylko ocen ludzkich)

**Przykład:**

```
Pytanie: "Wyjaśnij kwantową mechanikę"
Odpowiedź 1: "To skomplikowane" ❌ (kciuk w dół)
Odpowiedź 2: "Kwantowa mechanika to teoria..." ✅ (kciuk w górę)

Model uczy się: dawać szczegółowe, pomocne odpowiedzi
```

**Wynik:**

- Model staje się coraz lepszy w czasie
- Uczy się preferencji użytkowników
- Generuje bardziej pożądane odpowiedzi

### Podsumowanie faz treningu

| Faza | Dane | Koszt | Czas | GPU |
|------|------|-------|------|-----|
| **Pre-training** | 10 TB tekstu | Bardzo wysoki | Miesiące | Tysiące |
| **Fine-tuning** | 100 000 przykładów | Wysoki | Tygodnie | Setki |
| **RL** | Oceny użytkowników | Niski | Ciągły | Minimalny |

---

## Krok 4. Architektura transformatora i sieci neuronowe

### Co to jest sieć neuronowa?

**Sieć neuronowa** to system inspirowany mózgiem, który składa się z:

- **Węzłów (neuronów)** — przetwarzają informacje
- **Połączeń (wag)** — określają, jak węzły się komunikują
- **Warstw** — każda warstwa przetwarza dane na innym poziomie

### Architektura transformatora

LLM używają **architektury transformatora** (Transformer Architecture), która:

- Składa się z wielu warstw sieci neuronowych
- Przetwarza całe sekwencje tekstu jednocześnie
- Używa mechanizmu **uwagi (attention)** — skupia się na ważnych częściach tekstu

### Jak działa predykcja następnego słowa?

```
Tekst: "Kot siedzi na..."
    ↓
Sieć neuronowa analizuje wzorce
    ↓
Widzi, że po "Kot siedzi na" często następuje "macie" lub "podłodze"
    ↓
Oblicza prawdopodobieństwo każdego słowa
    ↓
Wybierze najbardziej prawdopodobne: "macie"
```

**Kluczowe:** Model nie "wie" co to kot — nauczył się **wzorców**, że "kot siedzi na macie" jest częstą kombinacją w języku.

---

## Krok 5. Tokeny: Jak LLM widzi tekst

### Czym są tokeny?

**Tokeny** to sposób, w jaki LLM reprezentuje tekst jako **liczby**. Sieć neuronowa potrzebuje liczb do obliczeń, więc tekst musi być zamieniony na tokeny.

### Jak działa tokenizacja?

**Przykład:**

```
Tekst: "Co mogę dzisiaj zjeść?"
Tokeny: [Co] [ mogę] [ dzisiaj] [ zjeść] [?]
Token IDs: [1234] [5678] [9012] [3456] [7890]
```

**Ważne:**

- **Nie każde słowo = jeden token**
- Tokeny mogą być:
  - Całym słowem: "kot" = 1 token
  - Częścią słowa: "niewidoczne" = 2 tokeny ("nie" + "widoczne")
  - Znakiem interpunkcyjnym: "." = 1 token
  - Częścią znaku specjalnego

### Przykład tokenizacji

```
Tekst: "Niewidoczne koty."
Tokeny:
- "Niewidoczne" → 2 tokeny
- " koty" → 1 token
- "." → 1 token
Razem: 4 tokeny
```

### Kalkulator tokenów

- **1 token ≈ 4 znaki** w języku angielskim
- **1500 słów ≈ 2048 tokenów**
- **Różne języki** mają różne współczynniki tokenizacji

**Narzędzie do sprawdzania tokenów:**

- OpenAI Tokenizer: <https://platform.openai.com/tokenizer>
- Możesz wpisać tekst i zobaczyć, jak jest podzielony na tokeny

---

## Krok 6. Limity tokenów (Context Window)

### Czym jest limit tokenów?

Każdy LLM ma **maksymalną liczbę tokenów**, które może przetworzyć jednocześnie. To nazywa się **oknem kontekstowym (context window)**.

### Przykłady limitów tokenów (2025)

| Model | Limit tokenów | Przybliżona liczba słów |
|-------|---------------|------------------------|
| **GPT-4 Turbo** | 128,000 | ~100,000 słów |
| **GPT-4 Omni** | 128,000 | ~100,000 słów |
| **Claude 3.5 Sonnet** | 200,000 | ~150,000 słów |
| **Gemini 1.5 Pro** | 2,000,000 | ~1,500,000 słów |
| **Llama 2** | 4,000 | ~3,000 słów |
| **Llama 3** | 128,000 | ~100,000 słów |

### Dlaczego to ważne?

**Problem:**
Gdy osiągniesz limit tokenów, model **zapomni** wcześniejszą część rozmowy.

**Przykład:**

```
Rozmowa:
1. "Opowiedz mi historię o lisie" (1000 tokenów)
2. "Teraz opowiedz o żabie" (500 tokenów)
3. "Przypomnij mi historię o lisie" (500 tokenów)

Jeśli limit to 2000 tokenów:
- Model pamięta tylko ostatnie 2000 tokenów
- Nie pamięta historii o lisie (była za wcześnie)
- Odpowie: "Nie pamiętam historii o lisie"
```

**Rozwiązanie:**

- Używaj **RAG (Retrieval Augmented Generation)** — przechowuj kontekst w bazie danych
- Używaj **technik kompresji kontekstu**
- Wybieraj modele z większymi limitami dla długich rozmów

---

## Krok 7. Open Source vs. Zamknięte modele

### Open Source LLM (np. Llama 2/3, Mistral, Qwen)

**Zalety:**

- ✅ Możesz **pobrać oba pliki** (parametry + uruchomienie)
- ✅ Możesz **uruchomić lokalnie** na swoim komputerze
- ✅ **Maksymalne bezpieczeństwo danych** — nic nie przechodzi przez internet
- ✅ **Darmowe** (poza kosztami sprzętu)
- ✅ Możesz **modyfikować** kod
- ✅ Możesz **dostroić** model do swoich potrzeb

**Wady:**

- ❌ Wymaga **mocnego sprzętu** (GPU)
- ❌ Zwykle **mniejsze limity tokenów**
- ❌ Może być **wolniejsze** niż cloud API
- ❌ Wymaga **wiedzy technicznej** do instalacji

**Przykłady:**

- Llama 2/3 (Meta)
- Mistral (Mistral AI)
- Qwen (Alibaba)
- DeepSeek

### Zamknięte LLM (np. GPT-4, Claude)

**Zalety:**

- ✅ **Bardzo łatwe** w użyciu (tylko API)
- ✅ **Najlepsze modele** (GPT-4, Claude)
- ✅ **Duże limity tokenów**
- ✅ **Szybkie** (mocne serwery)
- ✅ **Ciągłe aktualizacje**

**Wady:**

- ❌ **Nie możesz pobrać** plików
- ❌ **Nie możesz uruchomić lokalnie**
- ❌ **Dane przechodzą przez internet** (kwestie prywatności)
- ❌ **Płatne** (za tokeny)
- ❌ **Brak kontroli** nad modelem

**Przykłady:**

- GPT-4, GPT-3.5 (OpenAI)
- Claude (Anthropic)
- Gemini (Google)

### Kiedy używać którego?

**Użyj Open Source, gdy:**

- Potrzebujesz **maksymalnej prywatności**
- Masz **mocny sprzęt** (GPU)
- Chcesz **dostroić** model
- Masz **ograniczony budżet** (długoterminowo)

**Użyj Zamkniętego, gdy:**

- Potrzebujesz **najlepszej jakości**
- Nie masz **mocnego sprzętu**
- Chcesz **łatwości użycia**
- Masz **budżet** na API

---

## Krok 8. Koszty tokenów

### Jak działają koszty?

**Zasada:** Płacisz za **każdy token**, który:

- Wysyłasz do modelu (input tokens)
- Otrzymujesz z modelu (output tokens)

### Przykładowe ceny (2025)

| Model | Input (1M tokenów) | Output (1M tokenów) |
|-------|-------------------|---------------------|
| **GPT-4 Turbo** | $10 | $30 |
| **GPT-3.5 Turbo** | $0.50 | $1.50 |
| **Claude 3.5 Sonnet** | $3 | $15 |
| **Llama 2 (lokalnie)** | $0 | $0 |

**Przykład kosztów:**

```
Rozmowa:
- Twoje pytanie: 100 tokenów
- Odpowiedź modelu: 200 tokenów
- Razem: 300 tokenów

Koszt (GPT-3.5 Turbo):
- Input: 100 / 1,000,000 × $0.50 = $0.00005
- Output: 200 / 1,000,000 × $1.50 = $0.0003
- Razem: ~$0.00035 (prawie darmowe!)
```

**Ważne:**

- Długie rozmowy = więcej tokenów = wyższe koszty
- Modele open source = $0 (ale koszt sprzętu)
- Zawsze sprawdzaj limity i koszty przed użyciem

---

## Krok 9. Prompt Engineering — wprowadzenie

### Czym jest prompt engineering?

**Prompt engineering** to sztuka formułowania pytań/poleceń w taki sposób, aby otrzymać najlepsze odpowiedzi od LLM.

### Przykłady dobrych i złych promptów

**Zły prompt:**

```
"Co zjeść?"
```

- Zbyt ogólne
- Model nie wie kontekstu
- Odpowiedź może być nieprzydatna

**Dobry prompt:**

```
"Jestem wegetarianinem, mam 30 minut na przygotowanie obiadu. 
Co mogę zjeść? Podaj 3 opcje z krótkim przepisem."
```

- Konkretne wymagania
- Jasny kontekst
- Określony format odpowiedzi

### Podstawowe zasady

1. **Bądź konkretny** — określ, czego dokładnie potrzebujesz
2. **Dodaj kontekst** — podaj tło sytuacji
3. **Określ format** — powiedz, jak chcesz otrzymać odpowiedź
4. **Użyj przykładów** — pokaż modelowi, czego oczekujesz
5. **Iteruj** — poprawiaj prompt na podstawie wyników

**Więcej o prompt engineering w kolejnych dniach kursu!**

---

## Rozszerzenia i zaawansowane koncepcje

### Techniki rozszerzania kontekstu

1. **RAG (Retrieval Augmented Generation)**
   - Przechowuj kontekst w bazie danych wektorowej
   - Pobieraj relevantne informacje przed generowaniem odpowiedzi
   - Omówimy to szczegółowo w kolejnych dniach

2. **Kompresja kontekstu**
   - Podsumowywanie długich rozmów
   - Usuwanie nieistotnych części
   - Zachowanie kluczowych informacji

3. **Hierarchiczne konteksty**
   - Przechowywanie kontekstu na różnych poziomach
   - Łączenie krótkich i długich kontekstów

### Fine-tuning własnego modelu

Z modelami open source możesz:

1. Pobrać wstępnie wytrenowany model
2. Dodać własne dane treningowe
3. Dostroić model do swoich potrzeb
4. Uruchomić lokalnie

**Przykład użycia:**

- Dostrojenie modelu do języka branżowego
- Tworzenie specjalistycznego asystenta
- Optymalizacja pod konkretne zadania

---

## Ćwiczenia praktyczne

### Ćwiczenie 1: Zrozumienie tokenów

1. Otwórz OpenAI Tokenizer: <https://platform.openai.com/tokenizer>
2. Wpisz różne teksty:
   - "Cześć, jak się masz?"
   - "Niewidoczne koty biegają po ogrodzie."
   - Długi akapit z artykułu
3. Obserwuj:
   - Ile tokenów ma każdy tekst?
   - Jak tekst jest podzielony na tokeny?
   - Czy każde słowo = jeden token?

### Ćwiczenie 2: Porównanie limitów tokenów

1. Sprawdź dokumentację różnych modeli:
   - GPT-4 Turbo
   - Claude 3.5 Sonnet
   - Llama 3
   - Gemini 1.5 Pro
2. Zrób tabelę porównawczą:
   - Limit tokenów
   - Koszt (jeśli dostępny)
   - Zalety/wady
3. Zidentyfikuj, który model najlepiej pasuje do:
   - Krótkich rozmów
   - Długich dokumentów
   - Analizy kodu

### Ćwiczenie 3: Testowanie promptów

1. Utwórz prosty prompt:

   ```
   "Wyjaśnij, czym jest API"
   ```

2. Przetestuj w ChatGPT/Claude
3. Ulepsz prompt:

   ```
   "Wyjaśnij, czym jest API w kontekście automatyzacji. 
   Użyj prostych przykładów i maksymalnie 3 akapitów."
   ```

4. Porównaj odpowiedzi — która jest lepsza i dlaczego?

### Ćwiczenie 4: Kalkulacja kosztów

1. Załóż scenariusz:
   - 1000 użytkowników dziennie
   - Każdy wysyła 5 wiadomości (średnio 100 tokenów każda)
   - Model odpowiada (średnio 200 tokenów każda)
2. Oblicz:
   - Łączną liczbę tokenów dziennie
   - Koszt dzienny (dla GPT-3.5 Turbo)
   - Koszt miesięczny
3. Porównaj z kosztami innych modeli

### Ćwiczenie 5: Open Source vs. Zamknięte

1. Utwórz listę wymagań dla swojego projektu:
   - Prywatność danych
   - Budżet
   - Jakość odpowiedzi
   - Szybkość
   - Elastyczność
2. Oceń każdy wymóg (1-5)
3. Porównaj open source vs. zamknięte modele
4. Wybierz najlepsze rozwiązanie dla swojego projektu

---

## Projekt praktyczny: "LLM Cost Calculator & Optimizer"

Stwórz system, który analizuje użycie LLM i optymalizuje koszty.

### Wymagania projektu

1. **Komponent 1: Kalkulator tokenów**
   - Wprowadź tekst lub wczytaj plik
   - Oblicz liczbę tokenów
   - Wyświetl podział na tokeny
   - Oszacuj koszt dla różnych modeli

2. **Komponent 2: Analiza konwersacji**
   - Wczytaj historię rozmowy
   - Zidentyfikuj, kiedy zbliżasz się do limitu tokenów
   - Zaproponuj optymalizacje (skrócenie, podsumowanie)

3. **Komponent 3: Optymalizator promptów**
   - Analizuj prompty pod kątem:
     - Liczby tokenów
     - Jakości (użyj LLM do oceny)
     - Sugeruj ulepszenia

4. **Komponent 4: Dashboard kosztów**
   - Śledź użycie tokenów w czasie
   - Oblicz koszty dla różnych modeli
   - Wygeneruj raporty (dzienne, tygodniowe, miesięczne)
   - Zapisz do Google Sheets lub Airtable

### Rozszerzenia (opcjonalne)

- Integracja z OpenAI API do rzeczywistego śledzenia kosztów
- Rekomendacje, który model użyć dla danego zadania
- Automatyczne optymalizacje promptów
- Alerty o przekroczeniu budżetu
- Porównanie kosztów open source vs. zamknięte modele

### Korzyści z projektu

- Praktyczne zrozumienie tokenów i kosztów
- Narzędzie do optymalizacji budżetu
- Doświadczenie w analizie danych
- Przydatne narzędzie do codziennej pracy

---

## Podsumowanie kluczowych pojęć

| Pojęcie | Definicja |
|---------|-----------|
| **LLM** | Large Language Model — duży model językowy |
| **Plik parametrów** | Ogromny plik z miliardami parametrów (wzorce językowe) |
| **Plik uruchomieniowy** | Kod uruchamiający model (inference code) |
| **Pre-training** | Faza treningu na ogromnych ilościach tekstu |
| **Fine-tuning** | Dostrajanie modelu na przykładach pytań i odpowiedzi |
| **Reinforcement Learning** | Uczenie z ocen użytkowników |
| **Token** | Reprezentacja tekstu jako liczby dla sieci neuronowej |
| **Context Window** | Maksymalna liczba tokenów, które model może przetworzyć |
| **Transformer** | Architektura sieci neuronowej używana w LLM |
| **Prompt Engineering** | Sztuka formułowania pytań do LLM |

---

## Linki do dokumentacji i zasobów

### Dokumentacja modeli

- **OpenAI Models**: <https://platform.openai.com/docs/models>
- **Anthropic Claude**: <https://docs.anthropic.com/claude/docs>
- **Google Gemini**: <https://ai.google.dev/docs>
- **Meta Llama**: <https://llama.meta.com>
- **Mistral AI**: <https://docs.mistral.ai>

### Narzędzia do tokenizacji

- **OpenAI Tokenizer**: <https://platform.openai.com/tokenizer>
- **Hugging Face Tokenizers**: <https://huggingface.co/docs/tokenizers>
- **tiktoken** (Python): <https://github.com/openai/tiktoken>

### Porównania modeli

- **Model Cards**: Sprawdź dokumentację każdego modelu
- **Benchmarki**: Sprawdź wyniki na różnych zadaniach

### Materiały edukacyjne

- **Transformer Architecture**: <https://jalammar.github.io/illustrated-transformer/>
- **How LLMs Work**: <https://www.youtube.com/watch?v=zjkBMFhNj_g>
- **Tokenization Explained**: <https://huggingface.co/learn/nlp-course/chapter6/1>

### Społeczności

- **r/LocalLLaMA**: <https://www.reddit.com/r/LocalLLaMA/> (open source LLM)
- **OpenAI Community**: <https://community.openai.com>
- **Hugging Face Forums**: <https://discuss.huggingface.co>

### Kursy i tutoriale

- **Fast.ai LLM Course**: <https://www.fast.ai/>
- **Andrej Karpathy - LLM from scratch**: Sprawdź na YouTube
- **Hugging Face Course**: <https://huggingface.co/learn/nlp-course>

---

## Następne kroki

W kolejnych dniach będziemy:

- Konfigurować OpenAI API w n8n
- Budować pierwsze automatyzacje AI
- Optymalizować użycie tokenów
- Tworzyć agentów AI z LLM
- Uczyć się prompt engineering

**Pamiętaj**: Zrozumienie LLM i tokenów jest fundamentem pracy z agentami AI. Jeśli coś jest niejasne, wróć do tego materiału — to kluczowa wiedza!
