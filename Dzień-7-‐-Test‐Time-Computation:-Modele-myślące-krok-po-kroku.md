# Dzień 7 — Test-Time Computation: Modele myślące krok po kroku

## Wprowadzenie

W poprzednich dniach poznałeś standardowe modele LLM, które generują odpowiedzi bezpośrednio. W tym dniu poznasz **test-time computation** (obliczenia w czasie testu) — zaawansowaną technikę, która pozwala modelom "myśleć" przed udzieleniem odpowiedzi. To kolejna ewolucja w rozwoju modeli AI, która sprawia, że są one znacznie lepsze w zadaniach wymagających logicznego rozumowania.

## Krok 1. Czym jest test-time computation?

### Podstawowa definicja

**Test-time computation** (obliczenia w czasie testu) to technika, która pozwala modelom LLM generować **łańcuch myśli (chain of thought)** przed udzieleniem odpowiedzi. Model "myśli" krok po kroku, analizując problem, zamiast od razu generować odpowiedź.

### Prosta analogia: Myślenie szybkie vs. wolne

**System 1 (Myślenie szybkie):**

- Automatyczne, intuicyjne odpowiedzi
- Przykład: "2 + 2 = ?" → Od razu "4"
- Używane przez standardowe modele LLM

**System 2 (Myślenie wolne):**

- Wymaga świadomego rozumowania
- Przykład: "17 × 9 ÷ 3 = ?" → Musisz przemyśleć krok po kroku
- Używane przez modele z test-time computation

**Źródło:** Koncepcja pochodzi z książki "Thinking Fast and Slow" autorstwa Daniela Kahnemana.

### Jak to działa?

**Standardowy model LLM:**

```text
Pytanie: "17 × 9 ÷ 3 = ?"
    ↓
Model generuje odpowiedź bezpośrednio
    ↓
Odpowiedź: "51" (może być błędna)
```

**Model z test-time computation:**

```text
Pytanie: "17 × 9 ÷ 3 = ?"
    ↓
Model generuje łańcuch myśli:
"Muszę obliczyć 17 × 9 ÷ 3.
Najpierw 17 × 9 = 153
Następnie 153 ÷ 3 = 51"
    ↓
Odpowiedź: "51" (z uzasadnieniem)
```

---

## Krok 2. Chain of Thought (Łańcuch myśli)

### Czym jest Chain of Thought?

**Chain of Thought (CoT)** to sekwencja kroków rozumowania, które model generuje przed udzieleniem odpowiedzi. To "myśli" modelu — proces, przez który przechodzi, aby rozwiązać problem.

### Przykład Chain of Thought

**Pytanie matematyczne:**

```text
"Oblicz: (15 + 7) × 3 - 12"
```

**Chain of Thought:**

```text
Krok 1: Najpierw obliczam nawias: 15 + 7 = 22
Krok 2: Następnie mnożę: 22 × 3 = 66
Krok 3: Na końcu odejmuję: 66 - 12 = 54
Krok 4: Sprawdzam obliczenia: (22 × 3) - 12 = 66 - 12 = 54
```

**Odpowiedź:**

```text
"Wynik to 54. Obliczenia: (15 + 7) × 3 - 12 = 22 × 3 - 12 = 66 - 12 = 54"
```

### Korzyści Chain of Thought

1. **Lepsza jakość odpowiedzi** — model ma czas na przemyślenie problemu
2. **Przejrzystość** — widzisz, jak model doszedł do odpowiedzi
3. **Mniejsza liczba błędów** — szczególnie w matematyce i kodowaniu
4. **Możliwość debugowania** — możesz zobaczyć, gdzie model się pomylił

---

## Krok 3. Modele z test-time computation

### Modele OpenAI

#### GPT-5.1 Thinking (Najnowszy — Listopad 2025)

**Charakterystyka:**

- Najnowszy model OpenAI z **test-time computation** (wydany 12 listopada 2025)
- Dwa tryby: **GPT-5.1 Instant** (szybki) i **GPT-5.1 Thinking** (z rozumowaniem)
- **GPT-5.1 Thinking** przeznaczony do zadań wymagających zaawansowanego rozumowania
- Mniejsza liczba halucynacji w porównaniu do poprzednich modeli
- Lepsze przestrzeganie instrukcji
- Doskonałe w matematyce, kodowaniu, naukach ścisłych
- **Droższy** niż standardowe modele (sprawdź aktualne ceny)

**Przykład użycia w ChatGPT:**

- Wybierz model "GPT-5.1 Thinking"
- Model "myśli" przed udzieleniem odpowiedzi
- Możesz zobaczyć proces rozumowania
- Następnie otrzymasz odpowiedź z uzasadnieniem

#### o1, o1-mini (Starsze modele)

**Charakterystyka:**

- Modele z **test-time computation** (starsze wersje)
- Generują łańcuch myśli przed odpowiedzią
- **Bardzo drogie** (setki dolarów za milion tokenów)
- **Wolne** (odpowiedzi mogą trwać minuty)
- Nadal dostępne, ale GPT-5.1 Thinking jest nowszy i lepszy

**Uwaga:** GPT-5.1 Thinking jest rekomendowany jako najnowszy model z test-time computation.

### Modele innych dostawców

#### Grok (xAI)

**Charakterystyka:**

- Model Elona Muska
- Obsługuje tryb "myślenia"
- Generuje łańcuch myśli przed odpowiedzią
- Podobne właściwości do modeli OpenAI o1

**Jak używać:**

- W interfejsie Grok kliknij opcję "Think"
- Model wygeneruje łańcuch myśli
- Następnie udzieli odpowiedzi

#### DeepSeek (Open Source)

**Charakterystyka:**

- Model open source z test-time computation
- Można uruchomić lokalnie
- Generuje łańcuch myśli
- **Darmowy** (jeśli masz własny sprzęt)

**Jak używać:**

- W interfejsie DeepSeek wybierz tryb "Deep Think"
- Model wygeneruje łańcuch myśli
- Następnie udzieli odpowiedzi

---

## Krok 4. Kiedy używać modeli z test-time computation?

### ✅ Idealne zastosowania

#### 1. Matematyka

**Dlaczego?**

- Matematyka ma **jedną poprawną odpowiedź**
- Wymaga logicznego rozumowania krok po kroku
- Chain of Thought pomaga uniknąć błędów

**Przykład:**

```text
Pytanie: "Rozwiąż równanie: 3x² + 7x - 2 = 0"
Model z test-time computation:
- Analizuje równanie kwadratowe
- Oblicza deltę: Δ = 49 + 24 = 73
- Oblicza pierwiastki: x₁, x₂
- Sprawdza rozwiązanie
```

#### 2. Kodowanie

**Dlaczego?**

- Kod musi być **logicznie poprawny**
- Wymaga zrozumienia struktury i algorytmów
- Chain of Thought pomaga w debugowaniu

**Przykład:**

```text
Pytanie: "Napisz funkcję do sortowania listy"
Model z test-time computation:
- Analizuje wymagania
- Wybiera algorytm (np. quicksort)
- Planuje strukturę funkcji
- Pisze kod krok po kroku
- Sprawdza edge cases
```

#### 3. Nauki ścisłe

**Dlaczego?**

- Fizyka, chemia wymagają **precyzyjnych obliczeń**
- Wymagają zrozumienia zależności
- Chain of Thought zapewnia poprawność

**Przykład:**

```text
Pytanie: "Oblicz prędkość końcową spadającego obiektu"
Model z test-time computation:
- Identyfikuje wzór: v = √(2gh)
- Podstawia wartości
- Wykonuje obliczenia krok po kroku
- Sprawdza jednostki
```

### ❌ NIE używaj dla

#### 1. Kreatywne pisanie

**Dlaczego?**

- Kreatywne pisanie nie ma **jednej poprawnej odpowiedzi**
- Wymaga spontaniczności i kreatywności
- Chain of Thought może ograniczać kreatywność

**Przykład:**

```text
❌ Złe: Model z test-time computation do pisania postów na blogu
✅ Dobre: Standardowy model LLM (GPT-5 mini) do kreatywnego pisania
```

#### 2. Aplikacje wymagające szybkości

**Dlaczego?**

- Modele z test-time computation są **wolne** (minuty)
- Użytkownicy nie chcą czekać
- Standardowe modele są wystarczające

**Przykład:**

```text
❌ Złe: Chatbot customer service z modelem GPT-5.1 Thinking (za wolny)
✅ Dobre: Chatbot z GPT-5 mini (szybki i wystarczający)
```

#### 3. Aplikacje wymagające niskich kosztów

**Dlaczego?**

- Modele z test-time computation są **bardzo drogie**
- Tokeny "myślenia" kosztują więcej niż zwykłe tokeny
- Nieopłacalne dla większości zastosowań

**Przykład:**

```text
❌ Złe: Prosta automatyzacja z modelem GPT-5.1 Thinking (za drogie)
✅ Dobre: Automatyzacja z GPT-5 mini (tanie i wystarczające)
```

#### 4. Agenci AI z function calling

**Dlaczego?**

- Nie wszystkie modele z test-time computation obsługują **function calling**
- DeepSeek ma problemy z function calling
- Większość agentów AI potrzebuje function calling

**Przykład:**

```text
❌ Złe: Agent AI z modelem GPT-5.1 Thinking, który musi używać narzędzi (może nie działać)
✅ Dobre: Agent AI z GPT-5 mini + function calling (działa idealnie)
```

---

## Krok 5. Koszty i wydajność

### Koszty tokenów "myślenia"

**Ważne:** Modele z test-time computation generują **dwa typy tokenów:**

1. **Tokeny myślenia (thinking tokens)** — łańcuch myśli (niewidoczny dla użytkownika)
2. **Tokeny odpowiedzi (output tokens)** — finalna odpowiedź

**Koszty:**

- **Tokeny myślenia są droższe** niż zwykłe tokeny
- Przykład: o1 może generować 1000 tokenów myślenia + 200 tokenów odpowiedzi
- Płacisz za **wszystkie tokeny** (myślenie + odpowiedź)

**Przykład kosztów:**

```text
Standardowy model (GPT-5 mini):
- 200 tokenów odpowiedzi = $0.00012

Model z test-time computation (GPT-5.1 Thinking):
- 1000 tokenów myślenia = $X (bardzo drogie)
- 200 tokenów odpowiedzi = $Y
- Razem: znacznie drożej

Sprawdź aktualne ceny na: <https://openai.com/pl-PL/api/pricing/>
```

### Wydajność (szybkość)

**Standardowe modele:**

- Odpowiedź w **sekundach** (1-5 sekund)
- Idealne dla aplikacji czasu rzeczywistego

**Modele z test-time computation:**

- Odpowiedź w **minutach** (10-60+ sekund)
- Nie nadają się do aplikacji czasu rzeczywistego

**Porównanie:**

```text
Standardowy model:
Pytanie → [2 sekundy] → Odpowiedź

Model z test-time computation:
Pytanie → [Myślenie: 10 sekund] → [Odpowiedź: 2 sekundy] → Finalna odpowiedź
```

---

## Krok 6. Test-time computation w kontekście treningu

### Ewolucja treningu modeli

**Faza 1: Pre-training**

- Trening na ogromnych ilościach tekstu
- Model uczy się wzorców językowych

**Faza 2: Fine-tuning**

- Dostrajanie na przykładach pytań i odpowiedzi
- Model uczy się, jak odpowiadać

**Faza 3: Reinforcement Learning**

- Uczenie z ocen użytkowników
- Model poprawia się w czasie

**Faza 4: Test-time computation** ⭐ (NOWA)

- Model "myśli" przed odpowiedzią
- Opiera się na **czystym reinforcement learning**
- Model uczy się samodzielnie myśleć

### Jak działa test-time computation?

**Proces:**

1. Model otrzymuje pytanie
2. Generuje **łańcuch myśli** (niewidoczny dla użytkownika)
3. Analizuje łańcuch myśli
4. Generuje finalną odpowiedź na podstawie myśli

**Kluczowa różnica:**

- Standardowe modele: **bezpośrednia odpowiedź**
- Modele z test-time computation: **myślenie → odpowiedź**

---

## Krok 7. Praktyczne przykłady

### Przykład 1: Matematyka

**Pytanie:**

```text
"Rozwiąż: 2x + 5 = 17"
```

**Standardowy model (GPT-5 mini):**

```text
Odpowiedź: "x = 6"
(Czas: 2 sekundy)
```

**Model z test-time computation (GPT-5.1 Thinking):**

```text
Łańcuch myśli:
"Muszę rozwiązać równanie 2x + 5 = 17.
Krok 1: Odejmuję 5 z obu stron: 2x = 12
Krok 2: Dzielę przez 2: x = 6
Sprawdzam: 2(6) + 5 = 12 + 5 = 17 ✓"

Odpowiedź: "x = 6. Rozwiązanie: 2x + 5 = 17 → 2x = 12 → x = 6"
(Czas: 15 sekund)
```

**Wniosek:** Model z test-time computation daje lepsze wyjaśnienie, ale jest wolniejszy.

### Przykład 2: Kodowanie

**Pytanie:**

```text
"Napisz funkcję Python do znajdowania największego wspólnego dzielnika"
```

**Standardowy model:**

```python
def gcd(a, b):
    while b:
        a, b = b, a % b
    return a
```

**Model z test-time computation (GPT-5.1 Thinking):**

```text
Łańcuch myśli:
"Muszę napisać funkcję GCD.
Algorytm Euklidesa jest najlepszy.
Iteracyjna wersja jest wydajna.
Muszę obsłużyć edge cases."

Kod:
def gcd(a, b):
    # Algorytm Euklidesa
    while b:
        a, b = b, a % b
    return abs(a)  # Obsługa liczb ujemnych
```

**Wniosek:** Model z test-time computation generuje lepszy kod z komentarzami i obsługą edge cases.

---

## Krok 8. Kiedy NIE używać test-time computation

### Checklist: Czy używać modelu z test-time computation?

**Użyj modelu z test-time computation, jeśli:**

- ✅ Zadanie ma **jedną poprawną odpowiedź** (matematyka, kod)
- ✅ Potrzebujesz **przejrzystości** (chcesz zobaczyć rozumowanie)
- ✅ **Czas odpowiedzi nie jest krytyczny** (minuty są OK)
- ✅ **Koszt nie jest problemem** (masz budżet)
- ✅ Nie potrzebujesz **function calling**

**NIE używaj modelu z test-time computation, jeśli:**

- ❌ Potrzebujesz **kreatywności** (pisanie, marketing)
- ❌ Potrzebujesz **szybkości** (aplikacje czasu rzeczywistego)
- ❌ Masz **ograniczony budżet** (droższe tokeny)
- ❌ Potrzebujesz **function calling** (agenty AI z narzędziami)
- ❌ Budujesz **proste automatyzacje** (overkill)

### Przykłady decyzji

**Przykład 1: Kalkulator matematyczny**

```text
✅ Użyj: Model z test-time computation (GPT-5.1 Thinking)
Dlaczego: Matematyka, jedna poprawna odpowiedź, przejrzystość ważna
```

**Przykład 2: Chatbot customer service**

```text
❌ NIE używaj: Model z test-time computation
✅ Użyj: GPT-5 mini
Dlaczego: Potrzebna szybkość, proste pytania, niskie koszty
```

**Przykład 3: Generator postów na blogu**

```text
❌ NIE używaj: Model z test-time computation
✅ Użyj: GPT-5 mini
Dlaczego: Kreatywne pisanie, wiele poprawnych odpowiedzi
```

**Przykład 4: Agent AI do analizy danych**

```text
❌ NIE używaj: Model z test-time computation
✅ Użyj: GPT-5 mini + function calling
Dlaczego: Potrzebne narzędzia, szybkość, koszty
```

---

## Rozszerzenia i zaawansowane koncepcje

### Chain of Thought Prompting

Nawet standardowe modele mogą używać Chain of Thought, jeśli odpowiednio sformułujesz prompt:

**Zły prompt:**

```text
"Oblicz: 17 × 9 ÷ 3"
```

**Dobry prompt (z Chain of Thought):**

```text
"Oblicz krok po kroku: 17 × 9 ÷ 3

Krok 1: Oblicz 17 × 9
Krok 2: Podziel wynik przez 3
Krok 3: Podaj finalną odpowiedź"
```

**Wynik:** Standardowy model również wygeneruje Chain of Thought!

### Hybrid Approach (Podejście hybrydowe)

Możesz łączyć różne modele:

1. **Standardowy model** dla większości zadań
2. **Model z test-time computation** dla złożonych problemów matematycznych/kodowych

**Przykład workflow:**

```text
Pytanie użytkownika
    ↓
Czy to zadanie matematyczne/kodowe?
    ↓ TAK
Użyj modelu z test-time computation (GPT-5.1 Thinking)
    ↓ NIE
Użyj standardowego modelu (GPT-5 mini)
```

---

## Ćwiczenia praktyczne

### Ćwiczenie 1: Porównanie modeli

1. Otwórz ChatGPT
2. Zadaj to samo pytanie matematyczne dwóm modelom:
   - GPT-5 mini (standardowy)
   - GPT-5.1 Thinking (z test-time computation)
3. Porównaj:
   - Jakość odpowiedzi
   - Czas odpowiedzi
   - Przejrzystość rozumowania
4. Zdecyduj, który model lepiej pasuje do zadania

### Ćwiczenie 2: Chain of Thought Prompting

1. Otwórz OpenAI Playground
2. Użyj GPT-5 mini
3. Przetestuj dwa prompty:
   - **Bez CoT**: "Oblicz: 25 × 13 - 7"
   - **Z CoT**: "Oblicz krok po kroku: 25 × 13 - 7. Pokaż każdy krok."
4. Porównaj odpowiedzi — która jest lepsza?

### Ćwiczenie 3: Analiza kosztów

1. Sprawdź aktualne ceny modeli na <https://openai.com/pl-PL/api/pricing/>:
   - GPT-5 mini (standardowy)
   - GPT-5.1 Thinking (z test-time computation)
2. Oblicz koszt dla:
   - 1000 pytań matematycznych
   - Średnio 500 tokenów myślenia + 200 tokenów odpowiedzi (GPT-5.1 Thinking)
   - Średnio 200 tokenów odpowiedzi (GPT-5 mini)
3. Porównaj całkowite koszty

### Ćwiczenie 4: Kiedy używać którego modelu?

1. Utwórz listę 10 różnych zadań:
   - Matematyka
   - Kodowanie
   - Kreatywne pisanie
   - Analiza danych
   - Chatbot
   - itp.
2. Dla każdego zadania zdecyduj:
   - Model z test-time computation?
   - Standardowy model?
3. Uzasadnij każdą decyzję

### Ćwiczenie 5: Testowanie DeepSeek (opcjonalne)

1. Jeśli masz dostęp do DeepSeek, przetestuj tryb "Deep Think"
2. Porównaj z ChatGPT GPT-5.1 Thinking
3. Oceń:
   - Jakość odpowiedzi
   - Szybkość
   - Przejrzystość Chain of Thought

---

## Projekt praktyczny: "Inteligentny Router Modeli"

Stwórz system, który automatycznie wybiera odpowiedni model (z test-time computation lub bez) na podstawie typu zadania.

### Wymagania projektu

1. **Komponent 1: Klasyfikator zadań**
   - Analizuj pytanie użytkownika
   - Klasyfikuj typ zadania:
     - Matematyka/kod → Model z test-time computation
     - Kreatywne pisanie → Standardowy model
     - Pytanie ogólne → Standardowy model
   - Użyj LLM do klasyfikacji

2. **Komponent 2: Router modeli**
   - Na podstawie klasyfikacji wybierz model:
     - Matematyka/kod → GPT-5.1 Thinking (lub DeepSeek)
     - Inne → GPT-5 mini
   - Przekieruj zapytanie do odpowiedniego modelu

3. **Komponent 3: Optymalizacja kosztów**
   - Śledź użycie każdego modelu
   - Oblicz koszty
   - Sugeruj optymalizacje

4. **Komponent 4: Dashboard**
   - Wyświetl statystyki:
     - Ile zapytań do każdego modelu
     - Koszty
     - Średni czas odpowiedzi
   - Zapisz do Google Sheets lub Airtable

### Rozszerzenia (opcjonalne)

- Cache'owanie odpowiedzi dla podobnych pytań
- A/B testing — porównaj odpowiedzi z obu modeli
- Automatyczne przełączanie na podstawie kosztów
- Integracja z n8n

### Korzyści z projektu

- Praktyczne zrozumienie, kiedy używać którego modelu
- Optymalizacja kosztów
- Lepsze doświadczenie użytkownika
- Narzędzie do codziennego użytku

---

## Podsumowanie kluczowych pojęć

| Pojęcie | Definicja |
|---------|-----------|
| **Test-time computation** | Obliczenia w czasie testu — model "myśli" przed odpowiedzią |
| **Chain of Thought (CoT)** | Łańcuch myśli — sekwencja kroków rozumowania |
| **Thinking tokens** | Tokeny myślenia — droższe tokeny generowane podczas rozumowania |
| **System 1 thinking** | Myślenie szybkie — automatyczne, intuicyjne (standardowe modele) |
| **System 2 thinking** | Myślenie wolne — świadome rozumowanie (modele z test-time computation) |
| **GPT-5.1 Thinking** | Najnowszy model OpenAI z test-time computation (listopad 2025) |
| **o1, o1-mini** | Starsze modele OpenAI z test-time computation |
| **DeepSeek** | Model open source z test-time computation |

---

## Linki do dokumentacji i zasobów

### Dokumentacja modeli

- **OpenAI GPT-5.1**: <https://openai.com/pl-PL/index/introducing-gpt-5-1/>
- **OpenAI API Pricing**: <https://openai.com/pl-PL/api/pricing/>
- **OpenAI o1 Models**: <https://platform.openai.com/docs/models/o1>
- **DeepSeek**: <https://www.deepseek.com>
- **Grok (xAI)**: <https://x.ai>

### Materiały edukacyjne

- **Thinking Fast and Slow** (Książka): Daniel Kahneman
- **Chain of Thought Prompting**: <https://arxiv.org/abs/2201.11903>
- **Test-Time Computation**: Sprawdź dokumentację OpenAI

### Artykuły i badania

- **Chain of Thought Paper**: Sprawdź arXiv
- **Reasoning Models**: Przeszukaj dokumentację OpenAI
- **Test-Time Computation Explained**: Sprawdź blogi AI

### Narzędzia do testowania

- **ChatGPT** (z modelem GPT-5.1 Thinking)
- **OpenAI Playground** (z dostępem do GPT-5.1 Thinking)
- **DeepSeek Chat** (z trybem Deep Think)
- **Grok** (z trybem myślenia)

---

## Następne kroki

W kolejnych dniach będziemy:

- Uczyć się **function calling** — kluczowej funkcji dla agentów AI
- Budować agentów AI z narzędziami
- Integrować różne modele w automatyzacjach
- Optymalizować wybór modeli dla różnych zadań

**Pamiętaj**:

- Test-time computation jest potężne, ale **nie zawsze potrzebne**
- Używaj go tylko dla zadań z **jedną poprawną odpowiedzią** (matematyka, kod)
- Dla większości automatyzacji i agentów AI **standardowe modele są wystarczające**
- **Function calling** jest ważniejsze niż test-time computation dla agentów AI
