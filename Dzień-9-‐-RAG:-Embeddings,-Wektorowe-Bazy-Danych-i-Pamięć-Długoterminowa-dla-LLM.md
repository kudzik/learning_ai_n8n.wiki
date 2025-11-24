# Dzień 9 — RAG: Embeddings, Wektorowe Bazy Danych i Pamięć Długoterminowa dla LLM

## Wprowadzenie

W poprzednim dniu poznałeś function calling — sposób, w jaki LLM może używać zewnętrznych narzędzi. Teraz poznasz **RAG (Retrieval Augmented Generation)** — technologię, która daje LLM **pamięć długoterminową** i dostęp do własnej wiedzy. To kluczowa technologia dla agentów AI, która pozwala im "pamiętać" dokumenty, PDFy i wiedzę biznesową.

## Krok 1. Problem: Jak przekazać dodatkową wiedzę do LLM?

### Dwie główne opcje

#### Opcja 1: Context Learning (Nauka w kontekście)

- Wklejasz cały tekst bezpośrednio do promptu
- **Problem:** Ograniczone okno kontekstowe
- **Problem:** Kosztowne (płacisz za wszystkie tokeny)
- **Problem:** Nieefektywne dla dużych dokumentów

#### Opcja 2: RAG (Retrieval Augmented Generation) ⭐ (REKOMENDOWANE)

- Przechowujesz dokumenty w wektorowej bazie danych
- LLM wyszukuje tylko relevantne fragmenty
- **Zalety:** Skalowalne, efektywne, tanie
- **Zalety:** Działa z milionami dokumentów

### Przykład problemu

**Bez RAG:**

```text
Użytkownik: "Jakie są nasze polityki zwrotów?"

Problem: 
- Musisz wkleić cały dokument (1000 stron) do promptu
- To kosztuje setki tysięcy tokenów
- Model może się "zgubić" w tak dużym kontekście
```text

**Z RAG:**

```text
Użytkownik: "Jakie są nasze polityki zwrotów?"

Rozwiązanie:
1. Dokumenty są w wektorowej bazie danych
2. LLM wyszukuje tylko fragmenty o "politykach zwrotów"
3. Używa tylko relevantnych fragmentów (100 tokenów zamiast 100,000)
4. Tanie i efektywne
```text

---

## Krok 2. Czym jest RAG?

### Definicja

**RAG (Retrieval Augmented Generation)** to technika, która:

1. **Przechowuje** dokumenty w wektorowej bazie danych
2. **Wyszukuje** relevantne fragmenty na podstawie zapytania
3. **Używa** znalezionych fragmentów jako kontekstu dla LLM
4. **Generuje** odpowiedź na podstawie znalezionych informacji

### Analogia: Biblioteka

**Bez RAG:**

```text
Użytkownik: "Gdzie jest informacja o X?"
Bibliotekarz: "Muszę przeczytać wszystkie książki (1000 stron) 
              żeby znaleźć odpowiedź" ❌
```text

**Z RAG:**

```text
Użytkownik: "Gdzie jest informacja o X?"
Bibliotekarz: "Sprawdzam katalog (wektorowa baza danych)"
Katalog: "Informacja o X jest w książce Y, strona 45"
Bibliotekarz: "Czytam tylko stronę 45 i odpowiadam" ✅
```text

### Proces RAG (krok po kroku)

**Krok 1: Przygotowanie dokumentów**

```text
Dokumenty (PDF, tekst, markdown, CSV, itp.)
    ↓
Podział na fragmenty (chunks)
    ↓
Embeddings (wektoryzacja)
    ↓
Zapis do wektorowej bazy danych
```text

**Krok 2: Zapytanie użytkownika**

```text
Użytkownik: "Jakie są polityki zwrotów?"
    ↓
Embedding zapytania
    ↓
Wyszukiwanie podobnych wektorów w bazie
    ↓
Pobranie relevantnych fragmentów
    ↓
Dodanie do kontekstu LLM
    ↓
Generowanie odpowiedzi
```text

---

## Krok 3. Embeddings: Jak tekst staje się liczbami

### Czym są embeddings?

**Embeddings** to reprezentacja tekstu jako **wektory liczb** (np. [0.2, 1.5, -0.3, ...]). Te liczby kodują **znaczenie** tekstu w taki sposób, że podobne teksty mają podobne wektory.

### Jak działają embeddings?

**Proces:**

1. **Tekst wejściowy:** "Jabłko to owoc"
2. **Model embeddings** przetwarza tekst
3. **Wynik:** Wektor liczb [0.2, 1.5, -0.3, 0.8, ...] (zwykle 384, 768, 1536 wymiarów)

**Kluczowa właściwość:**

- Podobne słowa mają **podobne wektory**
- "Jabłko" i "Banan" (oba owoce) → wektory blisko siebie
- "Jabłko" i "Samochód" (różne kategorie) → wektory daleko od siebie

### Przykład wizualizacji

**Przestrzeń wektorowa (uproszczona do 2D):**

```text
        Owoce
         │
    Jabłko ●
         │
    Banan ●
         │
    ─────┼─────
         │
    Kot ●  Zwierzęta
         │
    Pies ●
         │
    Wilk ●
```text

**W rzeczywistości:** Przestrzeń jest **wielowymiarowa** (384-1536 wymiarów), ale zasada jest taka sama.

### Modele embeddings (Listopad 2025)

#### OpenAI Embeddings

**Model: text-embedding-3-large** (najnowszy — 2024/2025)

**Charakterystyka:**

- ✅ **1536 wymiarów** (największy)
- ✅ Najlepsza jakość
- ✅ Doskonałe dla zadań w języku angielskim
- ✅ Obsługa wielu języków (w tym polskiego)
- ✅ **Rekomendowany dla większości zastosowań**

**Ceny (2025):**

- $0.13 za 1 milion tokenów

**Model: text-embedding-3-small**

**Charakterystyka:**

- ✅ **1536 wymiarów** (można zmniejszyć do 512)
- ✅ Tańszy niż large
- ✅ Dobra jakość
- ✅ **Idealny dla większości projektów**

**Ceny (2025):**

- $0.02 za 1 milion tokenów

**Link:** <https://platform.openai.com/docs/guides/embeddings>

#### Cohere Embeddings

**Model: embed-english-v3.0** / **embed-multilingual-v3.0**

**Charakterystyka:**

- ✅ Doskonała jakość
- ✅ Wsparcie dla wielu języków
- ✅ Dobre dla zadań specjalistycznych

**Link:** <https://cohere.com/embed>

#### Open Source Embeddings

**Model: BGE (BAAI General Embedding)**

**Charakterystyka:**

- ✅ **Darmowe** (open source)
- ✅ Dobre wsparcie dla polskiego
- ✅ Można uruchomić lokalnie
- ✅ Popularne modele: bge-large-en, bge-base-en

**Link:** <https://huggingface.co/BAAI/bge-large-en>

**Model: Sentence Transformers**

**Charakterystyka:**

- ✅ Biblioteka Python z wieloma modelami
- ✅ Popularne: all-MiniLM-L6-v2, all-mpnet-base-v2
- ✅ **Darmowe** i łatwe w użyciu

**Link:** <https://www.sbert.net>

---

## Krok 4. Wektorowe bazy danych (Vector Databases)

### Czym jest wektorowa baza danych?

**Wektorowa baza danych** to specjalna baza danych zaprojektowana do przechowywania i wyszukiwania **wektorów** (embeddings). Pozwala na szybkie wyszukiwanie podobnych wektorów.

### Jak działa wyszukiwanie?

**Proces:**

1. **Zapytanie:** "Jabłko"
2. **Embedding zapytania:** [0.2, 1.5, -0.3, ...]
3. **Wyszukiwanie:** Baza znajduje wektory **najbliższe** do wektora zapytania
4. **Wynik:** Dokumenty zawierające "Jabłko", "Banan", "Owoc" (podobne znaczenie)

### Popularne wektorowe bazy danych (Listopad 2025)

#### Pinecone

**Charakterystyka:**

- ✅ **Managed service** (nie musisz hostować sam)
- ✅ Bardzo szybkie wyszukiwanie
- ✅ Skalowalne (miliony wektorów)
- ✅ Łatwa integracja z OpenAI
- ⚠️ Płatne (ale ma darmowy tier)

**Ceny (2025):**

- Free tier: 1 index, 100K wektorów
- Starter: $70/miesiąc

**Link:** <https://www.pinecone.io>

#### Weaviate

**Charakterystyka:**

- ✅ **Open source** (można hostować sam)
- ✅ Managed service również dostępny
- ✅ Bardzo szybkie
- ✅ Dobre wsparcie dla GraphQL

**Link:** <https://weaviate.io>

#### Chroma

**Charakterystyka:**

- ✅ **Open source** i darmowe
- ✅ Łatwe w użyciu
- ✅ Można uruchomić lokalnie
- ✅ **Idealne do nauki i małych projektów**

**Link:** <https://www.trychroma.com>

#### Qdrant

**Charakterystyka:**

- ✅ **Open source**
- ✅ Bardzo szybkie
- ✅ Dobre wsparcie dla Rust/Python
- ✅ Managed service dostępny

**Link:** <https://qdrant.tech>

#### Milvus

**Charakterystyka:**

- ✅ **Open source**
- ✅ Skalowalne (miliardy wektorów)
- ✅ Używane przez duże firmy
- ⚠️ Wymaga więcej konfiguracji

**Link:** <https://milvus.io>

#### FAISS (Facebook AI Similarity Search)

**Charakterystyka:**

- ✅ **Open source** (Facebook/Meta)
- ✅ Bardzo szybkie wyszukiwanie
- ✅ Biblioteka Python (nie pełna baza danych)
- ✅ **Idealne do małych projektów i eksperymentów**

**Link:** <https://github.com/facebookresearch/faiss>

### Porównanie baz danych (2025)

| Baza danych | Typ | Cena | Skalowalność | Łatwość użycia |
|-------------|-----|------|--------------|----------------|
| **Pinecone** | Managed | Płatne | Wysoka | ⭐⭐⭐⭐⭐ |
| **Weaviate** | Open source/Managed | Darmowe/Płatne | Wysoka | ⭐⭐⭐⭐ |
| **Chroma** | Open source | Darmowe | Średnia | ⭐⭐⭐⭐⭐ |
| **Qdrant** | Open source/Managed | Darmowe/Płatne | Wysoka | ⭐⭐⭐⭐ |
| **Milvus** | Open source | Darmowe | Bardzo wysoka | ⭐⭐⭐ |
| **FAISS** | Biblioteka | Darmowe | Średnia | ⭐⭐⭐ |

**Rekomendacja:**

- **Do nauki:** Chroma lub FAISS (darmowe, łatwe)
- **Do produkcji:** Pinecone lub Weaviate (skalowalne, szybkie)

---

## Krok 5. Jak działa RAG — szczegółowy proces

### Faza 1: Przygotowanie danych (Indexing)

**Krok 1: Ładowanie dokumentów**

```text
Dokumenty: PDF, tekst, markdown, CSV, itp.
```text

**Krok 2: Podział na fragmenty (Chunking)**

```text
Dokument (1000 stron)
    ↓
Podział na fragmenty (chunks) po 500-1000 tokenów
    ↓
Fragment 1: "Polityki zwrotów: ..."
Fragment 2: "Procedury reklamacji: ..."
Fragment 3: "Kontakt z klientem: ..."
...
```text

**Krok 3: Tworzenie embeddings**

```text
Fragment 1 → Embedding Model → [0.2, 1.5, -0.3, ...]
Fragment 2 → Embedding Model → [0.8, -0.1, 1.2, ...]
Fragment 3 → Embedding Model → [0.5, 0.9, -0.4, ...]
```text

**Krok 4: Zapis do bazy danych**

```text
Wektorowa baza danych:
- Fragment 1 + Embedding [0.2, 1.5, -0.3, ...]
- Fragment 2 + Embedding [0.8, -0.1, 1.2, ...]
- Fragment 3 + Embedding [0.5, 0.9, -0.4, ...]
```text

### Faza 2: Zapytanie (Querying)

**Krok 1: Zapytanie użytkownika**

```text
Użytkownik: "Jakie są polityki zwrotów?"
```text

**Krok 2: Embedding zapytania**

```text
"Jakie są polityki zwrotów?"
    ↓
Embedding Model
    ↓
[0.3, 1.4, -0.2, ...] (podobny do Fragment 1!)
```text

**Krok 3: Wyszukiwanie podobnych wektorów**

```text
Wektorowa baza danych:
- Fragment 1: [0.2, 1.5, -0.3, ...] ← NAJBLIŻSZY!
- Fragment 2: [0.8, -0.1, 1.2, ...]
- Fragment 3: [0.5, 0.9, -0.4, ...]
```text

**Krok 4: Pobranie relevantnych fragmentów**

```text
Znalezione fragmenty:
- Fragment 1: "Polityki zwrotów: Możesz zwrócić produkt w ciągu 30 dni..."
```text

**Krok 5: Dodanie do kontekstu LLM**

```text
Kontekst dla LLM:
"Na podstawie następujących informacji odpowiedz na pytanie:

Polityki zwrotów: Możesz zwrócić produkt w ciągu 30 dni...

Pytanie: Jakie są polityki zwrotów?"
```text

**Krok 6: Generowanie odpowiedzi**

```text
LLM: "Zgodnie z naszymi politykami, możesz zwrócić produkt 
      w ciągu 30 dni od zakupu..."
```text

---

## Krok 6. Analogia: Impreza (z transkrypcji)

### Wizualizacja klastrów

**Wektorowa baza danych = Impreza**

**Różne obszary (klastry):**

1. **Bar** — Faceci pijący piwo
   - Embeddings: [wysokie wartości w wymiarach związanych z "alkohol", "mężczyźni"]

2. **Parkiet taneczny** — Dziewczyny tańczące
   - Embeddings: [wysokie wartości w wymiarach związanych z "taniec", "kobiety"]

3. **Kącik AI** — Nerdy AI oglądające kurs
   - Embeddings: [wysokie wartości w wymiarach związanych z "AI", "nauka"]

**Jak działa wyszukiwanie:**

- **Tata szuka córki:** Idzie od razu na **parkiet** (wie, że tam jest)
- **Nie idzie do baru** (tam są faceci)
- **Nie idzie do kącika AI** (tam są nerdy)

**Podobnie w RAG:**

- **Zapytanie o "banany":** LLM szuka w **klastrze owoców**
- **Nie szuka w klastrze zwierząt** (tam są koty, psy)
- **Nie szuka w klastrze cen** (tam są liczby)

---

## Krok 7. RAG w agentach AI

### Przykład: Multi-Agent System z RAG

**Scenariusz:** Stworzenie artykułu na blogu o fitnessie

**CEO Agent:**

- Otrzymuje zadanie: "Stwórz artykuł na blogu o fitnessie"

**Pracownik 1: Ekspert Fitness (z RAG)**

- Ma dostęp do **wektorowej bazy danych** z wiedzą o fitnessie
- CEO pyta: "Jakie są najlepsze ćwiczenia?"
- Pracownik 1 → RAG: Wyszukuje w bazie wiedzy
- RAG zwraca: "Najlepsze ćwiczenia: przysiady, martwy ciąg, wyciskanie..."
- Pracownik 1 → CEO: "Oto wiedza o fitnessie"

**Pracownik 2: Kreatywny Pisarz**

- CEO przekazuje wiedzę o fitnessie
- Pracownik 2 pisze artykuł na blogu
- Pracownik 2 → CEO: "Artykuł gotowy"

**Pracownik 3: Social Media Manager**

- CEO przekazuje artykuł
- Pracownik 3 tworzy tweety
- Pracownik 3 zapisuje wszystko lokalnie (function calling)

**Rezultat:**

- ✅ Specjalistyczna wiedza (RAG) od Pracownika 1
- ✅ Kreatywny artykuł od Pracownika 2
- ✅ Tweety i zapisane pliki od Pracownika 3

### Function Calling + RAG

**Kombinacja dwóch technologii:**

```text
LLM otrzymuje zapytanie
    ↓
Czy potrzebuje informacji z bazy danych?
    ↓ TAK
Function Call: search_vector_db("zapytanie")
    ↓
RAG zwraca relevantne fragmenty
    ↓
LLM używa fragmentów w kontekście
    ↓
Generuje odpowiedź
```text

**Przykład:**

```text
Użytkownik: "Jakie są nasze polityki zwrotów?"

LLM → Function Call: search_vector_db("polityki zwrotów")
Vector DB → LLM: "Polityki zwrotów: 30 dni, oryginalne opakowanie..."
LLM → Użytkownik: "Zgodnie z naszymi politykami, możesz zwrócić 
                    produkt w ciągu 30 dni..."
```text

---

## Krok 8. Chunking: Podział dokumentów na fragmenty

### Dlaczego chunking jest ważny?

**Problem bez chunkingu:**

- Dokument 1000 stron = jeden embedding
- Wyszukiwanie zwraca cały dokument (nieefektywne)
- Kontekst dla LLM za duży

**Rozwiązanie: Chunking**

- Dokument 1000 stron → 1000 fragmentów po 1 stronę
- Każdy fragment = osobny embedding
- Wyszukiwanie zwraca tylko relevantne fragmenty

### Strategie chunkingu

#### 1. Fixed-size chunking

**Jak działa:**

- Dzieli tekst na fragmenty o stałym rozmiarze (np. 500 tokenów)
- Proste, ale może przecinać zdania

**Przykład:**

```text
Tekst: "To jest zdanie 1. To jest zdanie 2. To jest zdanie 3..."
Chunk 1: "To jest zdanie 1. To jest zdanie 2." (500 tokenów)
Chunk 2: "To jest zdanie 3. To jest zdanie 4." (500 tokenów)
```text

#### 2. Sentence-based chunking

**Jak działa:**

- Dzieli na podstawie zdań
- Zachowuje kontekst lepiej

**Przykład:**

```text
Tekst: "To jest zdanie 1. To jest zdanie 2. To jest zdanie 3..."
Chunk 1: "To jest zdanie 1. To jest zdanie 2." (2 zdania)
Chunk 2: "To jest zdanie 3. To jest zdanie 4." (2 zdania)
```text

#### 3. Semantic chunking

**Jak działa:**

- Dzieli na podstawie znaczenia (semantyki)
- Najlepsze, ale bardziej złożone

**Przykład:**

```text
Tekst: "Rozdział 1: Wprowadzenie. Rozdział 2: Metody..."
Chunk 1: "Rozdział 1: Wprowadzenie" (cały rozdział)
Chunk 2: "Rozdział 2: Metody" (cały rozdział)
```text

### Overlapping chunks

**Dlaczego?**

- Fragmenty mogą się nakładać (overlap)
- Zapewnia, że kontekst nie jest tracony na granicach

**Przykład:**

```text
Chunk 1: "Zdanie 1. Zdanie 2. Zdanie 3."
Chunk 2: "Zdanie 3. Zdanie 4. Zdanie 5." (overlap: Zdanie 3)
```text

---

## Krok 9. RAG vs. Fine-tuning

### Porównanie

| Aspekt | RAG | Fine-tuning |
|--------|-----|-------------|
| **Szybkość implementacji** | Szybka (godziny) | Wolna (dni/tygodnie) |
| **Koszt** | Niski (tylko embeddings + storage) | Wysoki (trening modelu) |
| **Aktualizacja danych** | Łatwa (dodaj do bazy) | Trudna (retrening) |
| **Skalowalność** | Wysoka (miliony dokumentów) | Ograniczona |
| **Elastyczność** | Wysoka (różne źródła danych) | Niska (jeden model) |
| **Jakość** | Zależy od jakości embeddings | Zależy od jakości treningu |

### Kiedy używać którego?

**Użyj RAG, gdy:**

- ✅ Potrzebujesz szybkiej implementacji
- ✅ Dane często się zmieniają
- ✅ Masz wiele różnych źródeł danych
- ✅ Chcesz niskie koszty
- ✅ Potrzebujesz skalowalności

**Użyj Fine-tuning, gdy:**

- ✅ Potrzebujesz bardzo specyficznego stylu odpowiedzi
- ✅ Dane są stabilne i nie zmieniają się często
- ✅ Masz budżet na trening
- ✅ Potrzebujesz najwyższej jakości dla konkretnego zadania

**Rekomendacja:** Dla większości zastosowań **RAG jest lepszym wyborem**.

---

## Rozszerzenia i zaawansowane koncepcje

### Hybrid Search

**Kombinacja wyszukiwania wektorowego i keyword search:**

- **Vector search:** Znajduje podobne znaczenie
- **Keyword search:** Znajduje dokładne dopasowania

**Przykład:**

```text
Zapytanie: "polityki zwrotów"

Vector search: Znajduje "zwroty", "reklamacje", "gwarancje"
Keyword search: Znajduje dokładne "polityki zwrotów"

Wynik: Kombinacja obu wyników
```text

### Re-ranking

**Dodatkowy krok po wyszukiwaniu:**

1. Wyszukiwanie zwraca 100 fragmentów
2. Re-ranker ocenia, które są najbardziej relevantne
3. Zwraca top 5-10 najlepszych

**Korzyści:**

- Lepsza jakość wyników
- Mniej tokenów w kontekście
- Niższe koszty

### Metadata filtering

**Filtrowanie na podstawie metadanych:**

**Przykład:**

```text
Zapytanie: "polityki zwrotów"
Metadata filter: data_utworzenia > "2024-01-01"

Wynik: Tylko najnowsze polityki
```text

---

## Ćwiczenia praktyczne

### Ćwiczenie 1: Zrozumienie embeddings

1. Użyj OpenAI Embeddings API (lub Sentence Transformers)
2. Utwórz embeddings dla słów:
   - "Jabłko"
   - "Banan"
   - "Kot"
   - "Pies"
3. Oblicz podobieństwo (cosine similarity) między wektorami
4. Sprawdź, które słowa są najbardziej podobne

### Ćwiczenie 2: Prosty RAG z Chroma

1. Zainstaluj Chroma: `pip install chromadb`
2. Utwórz prostą bazę danych wektorową
3. Dodaj kilka dokumentów tekstowych
4. Wykonaj wyszukiwanie podobieństwa
5. Zwróć relevantne fragmenty

### Ćwiczenie 3: Porównanie baz danych

1. Przetestuj 2-3 różne bazy danych:
   - Chroma (lokalna)
   - Pinecone (cloud, jeśli masz dostęp)
   - FAISS (biblioteka)
2. Porównaj:
   - Łatwość użycia
   - Szybkość wyszukiwania
   - Skalowalność

### Ćwiczenie 4: Chunking dokumentów

1. Pobierz długi dokument (PDF lub tekst)
2. Zaimplementuj różne strategie chunkingu:
   - Fixed-size
   - Sentence-based
   - Semantic (jeśli możliwe)
3. Porównaj jakość chunków

### Ćwiczenie 5: Pełny pipeline RAG

1. Przygotuj dokumenty (PDF, tekst)
2. Podziel na fragmenty
3. Utwórz embeddings (OpenAI lub open source)
4. Zapisz do wektorowej bazy danych
5. Wykonaj zapytanie i zwróć relevantne fragmenty
6. Użyj fragmentów jako kontekstu dla LLM

---

## Projekt praktyczny: "RAG Knowledge Base"

Stwórz system RAG, który przechowuje i wyszukuje wiedzę z dokumentów.

### Wymagania projektu

1. **Komponent 1: Przygotowanie danych**
   - Ładowanie dokumentów (PDF, tekst, markdown)
   - Podział na fragmenty (chunking)
   - Tworzenie embeddings (OpenAI lub open source)
   - Zapis do wektorowej bazy danych (Chroma, Pinecone, itp.)

2. **Komponent 2: Wyszukiwanie**
   - Przyjmowanie zapytań użytkownika
   - Embedding zapytania
   - Wyszukiwanie podobnych wektorów
   - Zwracanie top N relevantnych fragmentów

3. **Komponent 3: Integracja z LLM**
   - Dodawanie znalezionych fragmentów do kontekstu
   - Generowanie odpowiedzi przez LLM
   - Wyświetlanie odpowiedzi z źródłami

4. **Komponent 4: Dashboard**
   - Interfejs do dodawania dokumentów
   - Interfejs do zadawania pytań
   - Wyświetlanie odpowiedzi i źródeł
   - Statystyki (liczba dokumentów, zapytań, itp.)

### Rozszerzenia (opcjonalne)

- Multi-source RAG (wiele baz danych)
- Re-ranking wyników
- Metadata filtering
- Automatyczne aktualizacje dokumentów
- Integracja z n8n

### Korzyści z projektu

- Praktyczne zrozumienie RAG
- Doświadczenie z embeddings i wektorowymi bazami danych
- Narzędzie do codziennego użytku
- Fundament do budowania agentów AI z pamięcią

---

## Podsumowanie kluczowych pojęć

| Pojęcie | Definicja |
|---------|-----------|
| **RAG** | Retrieval Augmented Generation — technika dodawania wiedzy do LLM |
| **Embeddings** | Reprezentacja tekstu jako wektory liczb |
| **Wektorowa baza danych** | Baza danych do przechowywania i wyszukiwania wektorów |
| **Chunking** | Podział dokumentów na mniejsze fragmenty |
| **Vector search** | Wyszukiwanie podobnych wektorów w bazie danych |
| **Cosine similarity** | Metryka podobieństwa między wektorami |
| **Metadata filtering** | Filtrowanie wyników na podstawie metadanych |
| **Re-ranking** | Ponowne ocenianie wyników wyszukiwania |

---

## Linki do dokumentacji i zasobów

### Dokumentacja embeddings (2025)

- **OpenAI Embeddings**: <https://platform.openai.com/docs/guides/embeddings>
- **OpenAI Embeddings Pricing**: <https://openai.com/pl-PL/api/pricing/>
- **Cohere Embeddings**: <https://cohere.com/embed>
- **Sentence Transformers**: <https://www.sbert.net>
- **BGE Models**: <https://huggingface.co/BAAI>

### Dokumentacja wektorowych baz danych (2025)

- **Pinecone**: <https://docs.pinecone.io>
- **Weaviate**: <https://weaviate.io/developers/weaviate>
- **Chroma**: <https://docs.trychroma.com>
- **Qdrant**: <https://qdrant.tech/documentation>
- **Milvus**: <https://milvus.io/docs>
- **FAISS**: <https://github.com/facebookresearch/faiss>

### Materiały edukacyjne

- **RAG Explained (NVIDIA)**: Sprawdź artykuły NVIDIA o RAG
- **Vector Databases Explained**: Przeszukaj blogi AI
- **Embeddings Tutorial**: Sprawdź tutoriale na YouTube

### Narzędzia i biblioteki

- **LangChain RAG**: <https://python.langchain.com/docs/use_cases/question_answering>
- **LlamaIndex**: <https://www.llamaindex.ai> (framework do RAG)
- **Haystack**: <https://haystack.deepset.ai> (framework do RAG)

---

## Następne kroki

W kolejnych dniach będziemy:

- Budować pierwsze automatyzacje AI w n8n
- Integrować RAG z agentami AI
- Tworzyć agentów AI z pamięcią długoterminową
- Łączyć function calling z RAG

**Pamiętaj**:

- RAG to **fundament pamięci długoterminowej** dla LLM
- Embeddings są kluczowe — wybierz dobry model (OpenAI text-embedding-3-large dla najlepszej jakości)
- Wektorowe bazy danych — zacznij od Chroma (łatwe), przejdź na Pinecone (produkcja)
- Chunking jest ważny — eksperymentuj z różnymi strategiami
- RAG + Function Calling = **Potężny agent AI**

