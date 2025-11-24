# Dzień 10 — Instalacja n8n lokalnie: Pierwsze kroki

## Wprowadzenie

W poprzednich sekcjach poznałeś teorię automatyzacji, agentów AI, LLM, function calling i RAG. Teraz przechodzimy do praktyki — nauczysz się, jak zainstalować **n8n lokalnie** na swoim komputerze. To pozwoli Ci korzystać z n8n **całkowicie za darmo** i mieć pełną kontrolę nad swoimi automatyzacjami.

## Krok 1. Dlaczego instalować n8n lokalnie?

### Zalety instalacji lokalnej

**Kontrola i prywatność:**

- ✅ **Wszystkie dane pozostają na Twoim komputerze**
- ✅ Pełna kontrola nad bezpieczeństwem
- ✅ Brak limitów (nieograniczona liczba workflow)
- ✅ **Całkowicie darmowe** (self-hosted)

**Elastyczność:**

- ✅ Możliwość modyfikacji kodu (open source)
- ✅ Integracja z lokalnymi systemami
- ✅ Niezależność od internetu (dla niektórych operacji)

### Kiedy używać lokalnej instalacji?

**Użyj lokalnej instalacji, gdy:**

- Chcesz **maksymalną prywatność** danych
- Masz **ograniczony budżet** (darmowe)
- Potrzebujesz **nieograniczonych workflow**
- Chcesz **uczyć się** i eksperymentować

**Użyj n8n Cloud, gdy:**

- Potrzebujesz **łatwości użycia** (bez instalacji)
- Chcesz **automatyczne aktualizacje**
- Potrzebujesz **dostępu z wielu miejsc**
- Masz **budżet** na płatny plan

---

## Krok 2. Wymagania systemowe

### Wymagania podstawowe

**System operacyjny:**

- ✅ **Windows** 10/11
- ✅ **macOS** 10.15 lub nowszy
- ✅ **Linux** (Ubuntu, Debian, Fedora, itp.)

**Pamięć RAM:**

- Minimum: **2 GB**
- Rekomendowane: **4 GB** lub więcej

**Dysk:**

- Minimum: **500 MB** wolnego miejsca
- Rekomendowane: **1 GB** lub więcej

**Procesor:**

- Dowolny nowoczesny procesor (Intel, AMD, Apple Silicon)

### Wymagane oprogramowanie

**Node.js:**

- Wersja: **Node.js 18.x** lub **20.x** (LTS)
- Aktualna wersja LTS (Listopad 2025): **Node.js 20.11.0** lub nowsza
- Link: <https://nodejs.org>

**npm (Node Package Manager):**

- Zainstalowany automatycznie z Node.js
- Wersja: **10.x** lub nowsza

**Opcjonalnie: Docker**

- Jeśli wolisz używać Dockera zamiast Node.js
- Wersja: **Docker Desktop** najnowsza
- Link: <https://www.docker.com/products/docker-desktop>

---

## Krok 3. Instalacja Node.js

### Windows

**Metoda 1: Instalator (Rekomendowana dla początkujących)**

1. Przejdź na <https://nodejs.org>
2. Kliknij **"Download"** (pobierz wersję LTS)
3. Pobierz instalator `.msi` dla Windows
4. Uruchom instalator i postępuj zgodnie z instrukcjami
5. Zaznacz opcję **"Add to PATH"** (dodaj do ścieżki)
6. Zakończ instalację

**Weryfikacja instalacji:**

Otwórz **Command Prompt** (cmd) lub **PowerShell** i wpisz:

```bash
node --version
npm --version
```

Powinieneś zobaczyć:

```
v20.11.0  (lub nowsza)
10.2.4    (lub nowsza)
```

**Metoda 2: NVM for Windows (Opcjonalna — dla zaawansowanych)**

NVM (Node Version Manager) pozwala zarządzać wieloma wersjami Node.js.

1. Przejdź na <https://github.com/coreybutler/nvm-windows/releases>
2. Pobierz `nvm-setup.zip`
3. Rozpakuj i uruchom instalator
4. Po instalacji otwórz nowy terminal

**Użycie NVM:**

```bash
# Zainstaluj najnowszą wersję LTS
nvm install lts

# Użyj zainstalowanej wersji
nvm use lts

# Sprawdź zainstalowane wersje
nvm list
```

**Kiedy używać NVM?**

- Gdy potrzebujesz różnych wersji Node.js dla różnych projektów
- Gdy najnowsza wersja ma problemy z kompatybilnością
- Gdy chcesz łatwo przełączać się między wersjami

### macOS

**Metoda 1: Instalator (Rekomendowana)**

1. Przejdź na <https://nodejs.org>
2. Pobierz instalator `.pkg` dla macOS
3. Uruchom instalator i postępuj zgodnie z instrukcjami
4. Zakończ instalację

**Weryfikacja:**

Otwórz **Terminal** i wpisz:

```bash
node --version
npm --version
```

**Metoda 2: Homebrew (Dla użytkowników Homebrew)**

```bash
# Zainstaluj Homebrew (jeśli nie masz)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Zainstaluj Node.js
brew install node

# Weryfikacja
node --version
npm --version
```

**Metoda 3: NVM (Opcjonalna)**

```bash
# Zainstaluj NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Zrestartuj terminal lub uruchom:
source ~/.bashrc

# Zainstaluj Node.js LTS
nvm install --lts
nvm use --lts
```

### Linux (Ubuntu/Debian)

**Metoda 1: NodeSource Repository (Rekomendowana)**

```bash
# Zainstaluj Node.js 20.x
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Weryfikacja
node --version
npm --version
```

**Metoda 2: NVM (Opcjonalna)**

```bash
# Zainstaluj NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Zrestartuj terminal lub uruchom:
source ~/.bashrc

# Zainstaluj Node.js LTS
nvm install --lts
nvm use --lts
```

---

## Krok 4. Instalacja n8n

### Metoda 1: npx (Rekomendowana — najprostsza)

**npx** to narzędzie do uruchamiania pakietów npm bez konieczności ich instalacji globalnej.

**Instalacja globalna n8n:**

Otwórz terminal (Command Prompt, PowerShell, Terminal) i wpisz:

```bash
npm install n8n -g
```

**Co się dzieje:**

- `npm install` — instaluje pakiet
- `n8n` — nazwa pakietu
- `-g` — globalnie (dostępne z każdego miejsca)

**Czas instalacji:** Około 2-5 minut (zależy od prędkości internetu)

**Uruchomienie n8n:**

Po instalacji wpisz:

```bash
n8n
```

**Co się stanie:**

1. n8n rozpocznie uruchamianie (1-2 minuty)
2. Zobaczysz adres URL, np.: `http://localhost:5678`
3. Skopiuj ten adres i wklej do przeglądarki

### Metoda 2: Docker (Alternatywna)

**Jeśli wolisz używać Dockera:**

```bash
# Uruchom n8n w kontenerze Docker
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

**Zalety Dockera:**

- Izolacja środowiska
- Łatwe aktualizacje
- Spójne środowisko na różnych systemach

**Wady:**

- Wymaga zainstalowanego Dockera
- Więcej zasobów systemowych

---

## Krok 5. Pierwsze uruchomienie i konfiguracja

### Krok 1: Otwarcie n8n w przeglądarce

**Po uruchomieniu `n8n` w terminalu:**

1. Zobaczysz adres URL, np.: `http://localhost:5678`
2. Skopiuj ten adres
3. Wklej do przeglądarki (Chrome, Firefox, Safari, Edge)
4. Naciśnij Enter

### Krok 2: Rejestracja pierwszego użytkownika

**Formularz rejestracyjny:**

Wypełnij następujące pola:

- **Email** — Twój adres email (używany do logowania)
- **First Name** — Imię
- **Last Name** — Nazwisko
- **Password** — Hasło (minimum 8 znaków)
- **Confirm Password** — Potwierdzenie hasła

**Kliknij "Create Account"** (Utwórz konto)

**Ważne:**

- To konto jest **lokalne** — tylko na Twoim komputerze
- Nie jest powiązane z n8n Cloud
- Możesz mieć różne konta lokalnie i w chmurze

### Krok 3: Pierwszy widok n8n

**Po zalogowaniu zobaczysz:**

- **Pustą listę workflow** (na początku)
- Menu po lewej stronie
- Przycisk **"New Workflow"** (Nowy workflow)

**To normalne!** Na początku nie masz żadnych workflow.

---

## Krok 6. Przegląd interfejsu n8n

### Menu główne (lewa strona)

#### 1. Workflows (Przepływy pracy)

**Co to jest:**

- Lista wszystkich Twoich workflow
- Możesz przeszukiwać, filtrować i sortować

**Funkcje:**

- **Wyszukiwanie** — znajdź workflow po nazwie
- **Filtrowanie** — filtruj według statusu, tagów
- **Sortowanie** — według nazwy, daty ostatniej aktualizacji

**Przycisk "New Workflow":**

- Tworzy nowy, pusty workflow
- Otwiera edytor workflow (canvas)

#### 2. Credentials (Poświadczenia)

**Co to jest:**

- Miejsce do przechowywania **kluczy API** i **haseł**
- Bezpieczne przechowywanie danych uwierzytelniających

**Przykłady:**

- OpenAI API Key
- Airtable API Key
- Google Sheets credentials
- Gmail credentials

**Bezpieczeństwo:**

- Dane są **szyfrowane**
- Nie są widoczne w workflow
- Możesz używać tych samych credentials w wielu workflow

**Jak używać:**

- Utworzymy credentials krok po kroku w kolejnych dniach

#### 3. Executions (Egzekucje)

**Co to jest:**

- Historia **wszystkich uruchomień** workflow
- Możesz zobaczyć, które workflow działały i kiedy

**Informacje:**

- Status (sukces/błąd)
- Czas wykonania
- Data i godzina
- Szczegóły wykonania

**Korzyści:**

- Debugowanie błędów
- Monitorowanie wydajności
- Analiza użycia

#### 4. Templates (Szablony)

**Co to jest:**

- **Marketplace** z gotowymi szablonami workflow
- Darmowe i płatne szablony

**Kategorie:**

- Finanse
- Marketing
- CRM
- E-commerce
- AI & Machine Learning
- i wiele innych

**Jak używać:**

- Kliknij "Templates"
- Przeszukaj dostępne szablony
- Kliknij szablon, aby zobaczyć szczegóły
- Możesz kupić lub użyć darmowych

**Rekomendacja:**

- Najpierw naucz się podstaw workflow
- Potem eksploruj szablony dla inspiracji

#### 5. Variables (Zmienne)

**Co to jest:**

- **Globalne zmienne** dostępne we wszystkich workflow
- Przydatne do przechowywania wspólnych wartości

**Przykłady użycia:**

- API endpoints
- Wspólne konfiguracje
- Środowiska (dev, production)

**Jak używać:**

- Utworzymy zmienne w kolejnych dniach

#### 6. Help & Documentation (Pomoc)

**Dostępne zasoby:**

- **Quick Start** — szybki start dla początkujących
- **Documentation** — pełna dokumentacja n8n
- **Videos** — tutoriale wideo
- **Forum** — społeczność n8n
- **Courses** — kursy i tutoriale
- **Report Bug** — zgłaszanie błędów
- **Topics** — tematy i dyskusje

**Rekomendacja:**

- Zapoznaj się z dokumentacją — jest bardzo dobra
- Używaj forum, gdy masz pytania

### Menu użytkownika (prawy górny róg)

#### Settings (Ustawienia)

**Dostępne opcje:**

**Personal (Osobiste):**

- Imię, nazwisko
- Email
- Hasło
- Avatar

**User (Użytkownik):**

- Informacje o koncie
- Właściciel konta

**API (API Keys):**

- Tworzenie kluczy API
- Programowe korzystanie z n8n
- Integracja z innymi systemami

**Enterprise Features (Funkcje Enterprise):**

- Dostępne tylko w planie Enterprise
- External Servers
- Environments
- LDAP
- Log Streaming

**Wersja n8n:**

- Wyświetlana w lewym dolnym rogu
- Informacja o aktualnej wersji
- W kolejnym dniu nauczysz się aktualizować

### Canvas (Kanwa) — Edytor workflow

**Co to jest:**

- Główny obszar do tworzenia workflow
- Wizualny edytor z węzłami i połączeniami

**Jak działa:**

- **Węzły** — reprezentują akcje i wyzwalacze
- **Połączenia** — łączą węzły w przepływ
- **Drag & Drop** — przeciągnij i upuść węzły

**Zawsze zaczynaj od węzła wyzwalającego:**

- Każdy workflow musi mieć **wyzwalacz** (trigger)
- Wyzwalacz określa, kiedy workflow ma się uruchomić

**Więcej o węzłach w kolejnych dniach!**

---

## Krok 7. Aktualne wersje (Listopad 2025)

### Node.js

**Aktualna wersja LTS (Long Term Support):**

- **Node.js 20.11.0** lub nowsza (Listopad 2025)
- Wsparcie do kwietnia 2026

**Rekomendowana wersja:**

- **Node.js 20.x LTS** — stabilna, rekomendowana
- **Node.js 22.x** — najnowsza (może mieć nowe funkcje, ale mniej stabilna)

**Link do pobrania:**

- <https://nodejs.org>

### n8n

**Aktualna wersja (Listopad 2025):**

- **n8n 1.50.0** lub nowsza
- Sprawdź najnowszą wersję na: <https://github.com/n8n-io/n8n/releases>

**Jak sprawdzić wersję:**

- W n8n: Lewy dolny róg interfejsu
- W terminalu: `n8n --version`

**Aktualizacje:**

- n8n jest aktywnie rozwijane
- Nowe wersje wychodzą regularnie
- W kolejnym dniu nauczysz się aktualizować

### npm

**Aktualna wersja (Listopad 2025):**

- **npm 10.2.4** lub nowsza
- Zainstalowana automatycznie z Node.js

**Jak sprawdzić wersję:**

```bash
npm --version
```

---

## Krok 8. Rozwiązywanie problemów

### Problem 1: "n8n command not found"

**Przyczyna:**

- n8n nie jest zainstalowane globalnie
- Node.js nie jest w PATH

**Rozwiązanie:**

```bash
# Zainstaluj n8n globalnie
npm install n8n -g

# Jeśli nadal nie działa, sprawdź PATH
# Windows: Dodaj Node.js do zmiennych środowiskowych
# macOS/Linux: Sprawdź, czy ~/.npm-global/bin jest w PATH
```

### Problem 2: Port 5678 już zajęty

**Przyczyna:**

- Inna aplikacja używa portu 5678
- Inna instancja n8n już działa

**Rozwiązanie:**

```bash
# Uruchom n8n na innym porcie
n8n start --port 5679

# Lub zatrzymaj inną instancję n8n
```

### Problem 3: Błędy podczas instalacji npm

**Przyczyna:**

- Problemy z uprawnieniami
- Problemy z siecią

**Rozwiązanie:**

**Windows:**

- Uruchom terminal jako Administrator
- Sprawdź firewall/antywirus

**macOS/Linux:**

```bash
# Użyj sudo (ostrożnie!)
sudo npm install n8n -g

# Lepsze rozwiązanie: Skonfiguruj npm bez sudo
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH
```

### Problem 4: n8n działa wolno

**Przyczyna:**

- Za mało pamięci RAM
- Stary komputer

**Rozwiązanie:**

- Zamknij inne aplikacje
- Zwiększ pamięć RAM (jeśli możliwe)
- Rozważ użycie n8n Cloud

---

## Rozszerzenia i zaawansowane koncepcje

### Uruchamianie n8n jako usługa (Service)

**Windows (NSSM — Non-Sucking Service Manager):**

```bash
# Zainstaluj NSSM
# Pobierz z: https://nssm.cc/download

# Utwórz usługę
nssm install n8n "C:\Program Files\nodejs\node.exe" "C:\Users\YourName\AppData\Roaming\npm\node_modules\n8n\bin\n8n"
```

**macOS (LaunchAgent):**

Utwórz plik `~/Library/LaunchAgents/com.n8n.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.n8n</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/n8n</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
</dict>
</plist>
```

**Linux (systemd):**

Utwórz plik `/etc/systemd/system/n8n.service`:

```ini
[Unit]
Description=n8n workflow automation
After=network.target

[Service]
Type=simple
User=your-username
ExecStart=/usr/bin/n8n start
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### Konfiguracja zaawansowana

**Zmienne środowiskowe:**

Możesz skonfigurować n8n przez zmienne środowiskowe:

```bash
# Port (domyślnie 5678)
export N8N_PORT=5678

# Host (domyślnie localhost)
export N8N_HOST=0.0.0.0

# Środowisko (production, development)
export N8N_ENV=production

# Baza danych (domyślnie SQLite)
export DB_TYPE=postgresdb
export DB_POSTGRESDB_HOST=localhost
export DB_POSTGRESDB_DATABASE=n8n
```

**Więcej opcji:** <https://docs.n8n.io/hosting/configuration/environment-variables/>

---

## Ćwiczenia praktyczne

### Ćwiczenie 1: Instalacja Node.js

1. Sprawdź, czy masz zainstalowany Node.js:

   ```bash
   node --version
   npm --version
   ```

2. Jeśli nie masz, zainstaluj Node.js LTS z <https://nodejs.org>
3. Zweryfikuj instalację

### Ćwiczenie 2: Instalacja n8n

1. Zainstaluj n8n globalnie:

   ```bash
   npm install n8n -g
   ```

2. Poczekaj na zakończenie instalacji (2-5 minut)
3. Uruchom n8n:

   ```bash
   n8n
   ```

4. Skopiuj adres URL i otwórz w przeglądarce

### Ćwiczenie 3: Konfiguracja konta

1. Zarejestruj się w n8n (pierwsze uruchomienie)
2. Wypełnij formularz rejestracyjny
3. Zaloguj się do n8n
4. Sprawdź wszystkie sekcje menu:
   - Workflows
   - Credentials
   - Executions
   - Templates
   - Variables
   - Help

### Ćwiczenie 4: Eksploracja interfejsu

1. Kliknij "New Workflow"
2. Zobacz pusty canvas
3. Kliknij "+" (plus) — zobacz dostępne węzły
4. Przejrzyj różne kategorie węzłów
5. Zamknij canvas (nie zapisuj)

### Ćwiczenie 5: Sprawdzanie wersji

1. W n8n sprawdź wersję (lewy dolny róg)
2. W terminalu sprawdź wersję:

   ```bash
   n8n --version
   ```

3. Sprawdź wersję Node.js:

   ```bash
   node --version
   ```

4. Sprawdź wersję npm:

   ```bash
   npm --version
   ```

---

## Podsumowanie kluczowych pojęć

| Pojęcie | Definicja |
|---------|-----------|
| **n8n** | Open-source platforma do automatyzacji workflow |
| **Node.js** | Środowisko uruchomieniowe JavaScript (wymagane dla n8n) |
| **npm** | Node Package Manager — menedżer pakietów Node.js |
| **npx** | Narzędzie do uruchamiania pakietów npm bez instalacji |
| **Workflow** | Przepływ pracy — sekwencja węzłów wykonujących zadania |
| **Canvas** | Wizualny edytor workflow w n8n |
| **Credentials** | Bezpieczne przechowywanie kluczy API i haseł |
| **Executions** | Historia uruchomień workflow |
| **Templates** | Gotowe szablony workflow z marketplace |

---

## Linki do dokumentacji i zasobów

### Oficjalna dokumentacja

- **n8n Documentation**: <https://docs.n8n.io>
- **n8n GitHub**: <https://github.com/n8n-io/n8n>
- **n8n Community Forum**: <https://community.n8n.io>
- **n8n Templates**: <https://n8n.io/workflows>

### Instalacja i konfiguracja

- **Node.js Download**: <https://nodejs.org>
- **n8n Installation Guide**: <https://docs.n8n.io/hosting/installation/>
- **n8n Environment Variables**: <https://docs.n8n.io/hosting/configuration/environment-variables/>

### Narzędzia pomocnicze

- **NVM (Node Version Manager)**: <https://github.com/nvm-sh/nvm> (macOS/Linux)
- **NVM for Windows**: <https://github.com/coreybutler/nvm-windows>
- **Docker**: <https://www.docker.com/products/docker-desktop>

### Społeczności i wsparcie

- **n8n Discord**: Sprawdź na stronie n8n
- **n8n YouTube**: <https://www.youtube.com/c/n8n-io>
- **Stack Overflow**: Tag `n8n`

---

## Następne kroki

W kolejnych dniach będziemy:

- Aktualizować n8n do najnowszej wersji
- Poznawać alternatywy (n8n Cloud)
- Tworzyć pierwsze workflow
- Uczyć się o węzłach i ich konfiguracji
- Budować pierwsze automatyzacje

**Pamiętaj**:

- Instalacja lokalna n8n jest **całkowicie darmowa**
- Masz **nieograniczoną liczbę workflow**
- Wszystkie dane pozostają na **Twoim komputerze**
- Jeśli masz problemy z instalacją, możesz użyć **n8n Cloud** (darmowy plan dostępny)

---

## Ostatnia aktualizacja

Listopad 2025
