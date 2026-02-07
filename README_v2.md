# 🎓 Wstęp do Teleinformatyki - Kompendium dla Studenta

> **Motto:** *"Internet to po prostu komputery gadające do siebie przez kable i powietrze"*

---

## 📚 Spis treści

1. [Co to właściwie jest Internet?](#1-co-to-właściwie-jest-internet)
2. [Jak działają protokoły? (czyli zasady gry)](#2-jak-działają-protokoły)
3. [Warstwy sieci - jak cebula, ale lepsza](#3-warstwy-sieci)
4. [Adresy IP - numery telefonów dla komputerów](#4-adresy-ip)
5. [TCP vs UDP - niezawodny listonosz vs szybki gołąb](#5-tcp-vs-udp)
6. [DNS - książka telefoniczna internetu](#6-dns)
7. [Ethernet i WiFi - kable i fale](#7-ethernet-i-wifi)
8. [Bezpieczeństwo - jak się nie dać zhakować](#8-bezpieczeństwo)
9. [Pytania egzaminacyjne - konkretne odpowiedzi](#9-pytania-egzaminacyjne)

---

# 1. Co to właściwie jest Internet?

## Wyobraź sobie...

Internet to jak **gigantyczna sieć dróg**, gdzie:
- 🏠 **Twój komputer** = twój dom
- 🛣️ **Kable/WiFi** = drogi i autostrady  
- 📦 **Dane** = paczki, które wysyłasz i odbierasz
- 🚦 **Routery** = skrzyżowania z drogowskazami
- 📬 **Serwery** = sklepy i urzędy, do których jedziesz po coś

### Prosty przykład: co się dzieje gdy wpisujesz google.com?

```
1. 🖱️ Wpisujesz "google.com" w przeglądarkę

2. 🔍 Twój komputer pyta: "Hej DNS, jaki jest adres IP google.com?"
   DNS odpowiada: "142.250.185.206"

3. 📨 Twój komputer wysyła prośbę: "Daj mi stronę główną!"
   Ta prośba jest pakowana w "paczki" (pakiety)

4. 🚚 Paczki lecą przez routery (jak TIRy przez autostrady)
   Każdy router sprawdza adres i przekierowuje dalej

5. 🏢 Serwer Google odbiera prośbę i odsyła stronę HTML

6. 🖥️ Twoja przeglądarka składa wszystko i wyświetla stronę

Całość trwa ~50-200 milisekund!
```

---

# 2. Jak działają protokoły?

## Protokół = zasady komunikacji

**Analogia z życia:**
Gdy dzwonisz do kogoś, oboje wiecie że:
1. Pierwszy mówi "Halo?"
2. Drugi się przedstawia
3. Rozmawiacie na zmianę
4. Na końcu mówicie "Pa!"

To jest **protokół rozmowy telefonicznej**!

### Protokoły w internecie działają tak samo:

| Protokół | Do czego służy | Przykład z życia |
|----------|----------------|------------------|
| **HTTP** | Pobieranie stron WWW | Zamawianie jedzenia - prosisz, dostajesz |
| **SMTP** | Wysyłanie e-maili | Nadawanie listu na poczcie |
| **FTP** | Przesyłanie plików | Przeprowadzka - pakujesz i przewozisz |
| **DNS** | Tłumaczenie nazw na IP | Szukanie numeru w książce telefonicznej |

### Jak wygląda prawdziwa "rozmowa" HTTP?

```
TY (przeglądarka):
   "GET /index.html HTTP/1.1
    Host: www.onet.pl
    Accept: text/html"
    
    (Tłumaczenie: Daj mi stronę główną, jestem przeglądarką)

SERWER:
   "HTTP/1.1 200 OK
    Content-Type: text/html
    
    <html><body>Witaj na Onecie!</body></html>"
    
    (Tłumaczenie: Spoko, masz stronę)
```

---

# 3. Warstwy sieci

## Model warstwowy = podział obowiązków

**Wyobraź sobie wysyłanie paczki do kolegi w USA:**

```
📝 TY piszesz list           → Warstwa APLIKACJI
📦 Pakujesz w pudełko        → Warstwa TRANSPORTU  
🏷️ Naklejasz adres           → Warstwa SIECI
📮 Dajesz kurierowi          → Warstwa ŁĄCZA
✈️ Kurier wiezie fizycznie   → Warstwa FIZYCZNA
```

### Model TCP/IP (4 warstwy) - to naprawdę musisz znać!

| Warstwa | Co robi | Przykłady | Analogia |
|---------|---------|-----------|----------|
| **4. Aplikacji** | Treść wiadomości | HTTP, SMTP, DNS | List który piszesz |
| **3. Transportu** | Niezawodność dostawy | TCP, UDP | Numer przesyłki, potwierdzenie |
| **2. Sieci** | Adresowanie, routing | IP | Adres na paczce |
| **1. Dostępu do sieci** | Fizyczny przesył | Ethernet, WiFi | Kurier, samolot, droga |

### Jak to wygląda w praktyce?

```
Wysyłasz wiadomość "Siema!" na Messengerze:

Aplikacja:      "Siema!"
                    ↓ (dodaje nagłówek HTTP)
Transport:      [TCP: port 443] + "Siema!"
                    ↓ (dodaje nagłówek TCP)
Sieć:           [IP: 157.240.1.35] + [TCP] + "Siema!"
                    ↓ (dodaje nagłówek IP)
Łącze:          [MAC: aa:bb:cc:dd:ee:ff] + [IP] + [TCP] + "Siema!"
                    ↓ (ramka Ethernet/WiFi)
Fizyczna:       010110001010110... (bity lecą kablem/falami)
```

---

# 4. Adresy IP

## Adres IP = numer telefonu dla komputera

### IPv4 - stary dobry format (192.168.1.1)

```
       192    .    168    .    1      .    1
       └─┬─┘      └─┬─┘      └─┬─┘       └─┬─┘
    0-255       0-255       0-255       0-255
    
To są 4 liczby od 0 do 255, bo każda ma 8 bitów (2^8 = 256 możliwości)
Razem: 32 bity = ~4.3 miliarda adresów
```

### Problem: 4 miliardy to za mało!

Na świecie jest 8 miliardów ludzi, a jeszcze telefony, lodówki, samochody...

**Rozwiązania:**
1. **NAT** - wiele urządzeń pod jednym publicznym IP (tak działa twój router domowy)
2. **IPv6** - nowy format z 128 bitami (praktycznie nieskończona liczba adresów)

### Adresy prywatne vs publiczne

```
🏠 W DOMU (prywatne):              🌐 W INTERNECIE (publiczne):
   
Twój laptop:  192.168.1.100        Router widoczny jako:
Telefon:      192.168.1.101        89.64.52.17
Smart TV:     192.168.1.102        
                                   (wszyscy dzielsz jeden
                                    publiczny adres!)
```

**Zakresy prywatne (zapamiętaj!):**
- `10.x.x.x` - firmy, duże sieci
- `172.16-31.x.x` - średnie sieci  
- `192.168.x.x` - sieci domowe (twój router!)

### Maska sieci - który fragment to "ulica"?

```
IP:           192.168.1.100
Maska:        255.255.255.0   (albo /24)

192.168.1    .100
└────┬────┘   └─┬─┘
SIEĆ          HOST
(ulica)       (numer domu)

Wszystkie urządzenia 192.168.1.x są w tej samej sieci lokalnej!
```

---

# 5. TCP vs UDP

## Dwa sposoby wysyłania danych

### TCP - niezawodny listonosz 📮

```
TCP to jak wysyłanie paczki poleconej z potwierdzeniem odbioru:

1. Najpierw się łączycie (three-way handshake):
   TY:     "Hej, chcę pogadać" (SYN)
   SERWER: "Spoko, też chcę"   (SYN-ACK)
   TY:     "Super, zaczynamy!" (ACK)

2. Każda paczka danych jest numerowana
3. Odbiorca potwierdza każdy odbiór
4. Jeśli coś zginie - wysyłasz ponownie
5. Na koniec grzecznie się żegnacie (FIN)
```

**Kiedy TCP?**
- 🌐 Strony WWW (HTTP) - nie może zabraknąć kawałka strony
- 📧 E-mail (SMTP) - mail musi dojść w całości
- 📁 Pobieranie plików (FTP) - plik musi być kompletny

### UDP - szybki gołąb 🕊️

```
UDP to jak rzucanie listów przez okno:

- Nie ma nawiązywania połączenia
- Nie ma potwierdzenia odbioru
- Jeśli coś zginie - trudno, lecimy dalej
- Za to jest SZYBKO!
```

**Kiedy UDP?**
- 🎮 Gry online - lepsza płynność niż 100% dokładność
- 📞 Rozmowy (VoIP, Discord) - wolisz słyszeć z przerwami niż z opóźnieniem
- 📺 Streaming (Twitch, Netflix) - drobne glitche OK, lag nie OK
- 🔍 DNS - szybkie pytania i odpowiedzi

### Porównanie na jednym przykładzie:

```
Grasz w CS:GO i strzelasz:

Z TCP:                          Z UDP:
- Strzał wysłany                - Strzał wysłany
- Czekasz na potwierdzenie      - Od razu następny strzał
- "OK, dostałem"                - Jeśli 1 zginie - trudno
- Następny strzał               - Gra płynna!
→ LAG 200ms                     → LAG 20ms
```

---

# 6. DNS

## DNS = książka telefoniczna internetu

Ty pamiętasz: `google.com`  
Komputer potrzebuje: `142.250.185.206`

DNS tłumaczy jedno na drugie!

### Jak to działa krok po kroku

```
Wpisujesz: www.facebook.com

1. 🖥️ Twój komputer sprawdza CACHE
   "Czy już to kiedyś sprawdzałem?"
   → NIE

2. 📞 Pyta RESOLVER (zwykle twój ISP)
   "Jaki jest IP dla facebook.com?"
   
3. 🌍 Resolver NIE WIE, więc pyta ROOT SERVER
   "Kto zarządza .com?"
   → "Idź do serwera .com (192.5.6.30)"
   
4. 📋 Resolver pyta SERWER TLD (.com)
   "Kto zarządza facebook.com?"
   → "Serwer Facebook to ns1.facebook.com"
   
5. 🏢 Resolver pyta SERWER FACEBOOK
   "Jaki jest IP dla www.facebook.com?"
   → "157.240.1.35"

6. ✅ Resolver zapamiętuje i mówi twojemu komputerowi
   "To jest 157.240.1.35, użyj tego!"
```

### Typy rekordów DNS (często na egzaminie!)

| Rekord | Co przechowuje | Przykład |
|--------|----------------|----------|
| **A** | IPv4 | google.com → 142.250.185.206 |
| **AAAA** | IPv6 | google.com → 2607:f8b0:4004:800::200e |
| **MX** | Serwer email | gmail.com → alt1.gmail-smtp-in.l.google.com |
| **CNAME** | Alias (przekierowanie) | www.github.com → github.com |
| **NS** | Serwer nazw | facebook.com → ns1.facebook.com |

---

# 7. Ethernet i WiFi

## Ethernet - klasyczny kabel

### Adres MAC - "numer seryjny" urządzenia

```
Adres MAC: AA:BB:CC:DD:EE:FF
           └──┬──┘ └──┬──┘
         Producent  Unikalne ID
           
Jest przypisany "na stałe" do twojej karty sieciowej
(teoretycznie, ale można zmienić)
```

### Jak działa switch (przełącznik)?

```
Switch to "inteligentny rozdzielacz":

1. Komputer A wysyła ramkę do komputer B
   Źródło: AA:AA    Cel: BB:BB

2. Switch patrzy na źródło: "Aha, AA:AA jest na porcie 1"
   (zapisuje to w tabeli)

3. Switch patrzy na cel: "BB:BB? Nie znam..."
   Wysyła na WSZYSTKIE porty (flood)

4. Komputer B odpowiada
   Switch: "O, BB:BB jest na porcie 3" (zapisuje)

5. Następnym razem wie gdzie wysłać bezpośrednio!
```

## WiFi - fale radiowe

### Podstawowe standardy (zapamiętaj!)

| Standard | Pasmo | Prędkość max | Potocznie |
|----------|-------|--------------|-----------|
| 802.11n | 2.4 i 5 GHz | 600 Mb/s | WiFi 4 |
| 802.11ac | 5 GHz | 3.5 Gb/s | WiFi 5 |
| 802.11ax | 2.4, 5, 6 GHz | 9.6 Gb/s | WiFi 6 |

### Dlaczego 5 GHz jest szybsze ale ma mniejszy zasięg?

```
📻 2.4 GHz:                    📶 5 GHz:
- Wolniejsze                   - Szybsze
- Dalszy zasięg                - Krótszy zasięg
- Więcej zakłóceń              - Mniej zakłóceń
  (mikrofalówki, Bluetooth)
- Przenika przez ściany        - Gorzej przenika
```

**Pro tip:** Do grania/streamingu łącz się z 5 GHz, ale bądź blisko routera!

---

# 8. Bezpieczeństwo

## Typowe ataki i jak się bronić

### Man-in-the-Middle (człowiek pośrodku)

```
Normalnie:           Z atakiem:
TY ←→ BANK           TY ←→ 😈 ←→ BANK
                     Haker widzi wszystko!

Obrona: HTTPS (kłódka w przeglądarce!)
```

### Phishing

```
Email: "Drogi użytkowniku bąnku, kliknij tutaj..."
Link prowadzi do: bank-logowanie.ru 🚩

Obrona: 
- Sprawdzaj URL!
- Nie klikaj w linki z maili
- Bank NIGDY nie prosi o hasło przez email
```

### DDoS (Distributed Denial of Service)

```
Wyobraź sobie że milion ludzi dzwoni naraz do pizzerii.
Nikt się nie dodzwoni, serwer pada.

     😈😈😈
      ↘↓↙
       🖥️ 💥
     (serwer)
```

### Bezpieczeństwo WiFi

| Typ | Bezpieczeństwo | Czy używać? |
|-----|----------------|-------------|
| **Brak hasła** | ❌ Zero | NIGDY w domu |
| **WEP** | ❌ Łatwe do złamania | NIGDY |
| **WPA** | ⚠️ Słabe | Lepiej nie |
| **WPA2** | ✅ OK | Tak |
| **WPA3** | ✅✅ Najlepsze | Jeśli router obsługuje |

---

# 9. Pytania egzaminacyjne

## 🔌 BLOK PODSTAW KOMUNIKACJI

### P1: Schemat systemu telekomunikacyjnego

```
┌────────┐    ┌────────┐              ┌────────┐    ┌────────┐
│ MÓWISZ │───→│ TELEFON│───→ KABEL ───→│TELEFON │───→│SŁYSZYSZ│
│  (TY)  │    │  (kod) │   (kanał)    │ (dekod)│    │ (KTOŚ) │
└────────┘    └────────┘              └────────┘    └────────┘
  Źródło       Nadajnik     +szum       Odbiornik     Odbiorca
```

**Po polsku:**
- **Źródło** = ty mówiący do słuchawki
- **Nadajnik** = telefon zamieniający głos na sygnał elektryczny/cyfrowy
- **Kanał** = kabel/powietrze (tu dochodzą zakłócenia!)
- **Odbiornik** = telefon kolegi dekodujący sygnał
- **Odbiorca** = ucho kolegi


### P2: Sygnał analogowy vs cyfrowy

```
ANALOGOWY (ciągły):          CYFROWY (skoki):
      ╭─╮                       ┌─┐   ┌─┐
     ╱   ╲                      │ │   │ │
    ╱     ╲                   ──┘ └───┘ └──
   ╱       ─                   1  0   1  0

Jak winyl z winylowni    vs    Spotify
Fale w powietrzu         vs    MP3 na telefonie
```

**Dlaczego cyfrowy jest lepszy?**
- Można kopiować bez utraty jakości
- Łatwiej usunąć zakłócenia (regeneracja)
- Można kompresować (MP3, JPEG)


### P3: Co to aliasing?

```
Wyobraź sobie filmowanie śmigła helikoptera.

Jeśli kamera nagrywa za wolno (np. 24 klatki/s):
- Śmigło kręci się 25 obrotów/s
- Na filmie wygląda jakby stało lub kręciło się do tyłu!

To jest ALIASING - złudzenie przez za wolne próbkowanie.

Zasada: Próbkuj minimum 2x szybciej niż najwyższa częstotliwość sygnału!
        (twierdzenie Nyquista)
        
Głos ludzki: max 4 kHz → próbkuj minimum 8 kHz
CD audio: max 22 kHz → próbkuje 44.1 kHz ✓
```


### P4: Modulacja PCM (jak działa telefon cyfrowy?)

```
1. PRÓBKOWANIE - "robimy zdjęcia" dźwięku
   Ciągła fala → punkty 8000 razy na sekundę
   
   ∿∿∿∿∿ → • • • • • • • •

2. KWANTYZACJA - zaokrąglamy do najbliższego "schodka"
   Dokładna wartość → jedna z 256 możliwości
   
   3.7 → 4
   1.2 → 1

3. KODOWANIE - zamieniamy na bity
   4 → 00000100
   1 → 00000001

Wynik: 8000 próbek/s × 8 bitów = 64 kb/s (standard telefonu!)
```


---

## 🌐 BLOK SIECIOWY

### P1: Jak działa NAT?

```
W domu:                           W internecie:
   
Laptop: 192.168.1.100 ─┐
                       │     ┌──────────┐
Telefon: 192.168.1.101─┼────→│  ROUTER  │──→ 89.64.52.17
                       │     │   NAT    │
TV: 192.168.1.102 ─────┘     └──────────┘

Router podmienia adresy prywatne na jeden publiczny
i zapamiętuje kto co wysłał, żeby odpowiedzi trafiły
do właściwego urządzenia.
```

**Analogia:**  
Mieszkasz w akademiku. Cała akademik ma jeden adres (ul. Studencka 1).
Jak ktoś wysyła ci paczkę, portier sprawdza numer pokoju i przynosi.
NAT = portier


### P2: Różnica przełącznik vs router

```
SWITCH (przełącznik):              ROUTER:

Warstwa 2 (MAC)                    Warstwa 3 (IP)
Działa w JEDNEJ sieci              Łączy RÓŻNE sieci
Patrzy na adres MAC                Patrzy na adres IP
"Która wtyczka?"                   "Która sieć?"

[PC1]──┐                           Sieć A ───┐
[PC2]──┼──[SWITCH]──[PC4]                    ├──[ROUTER]──Internet
[PC3]──┘                           Sieć B ───┘
```


### P3: TCP three-way handshake

```
Jak umawiacie się na piwo przez SMS:

TY:     "Idziesz na piwo?" (SYN)
KOLEGA: "Jasne! Ty też?" (SYN-ACK)
TY:     "Tak, do zobaczenia!" (ACK)

Teraz oboje WIECIE że oboje WIECIE że idziecie.

TCP:      SYN →
         ← SYN-ACK
          ACK →
         [połączenie ustanowione]
```


### P4: DNS hierarchia

```
Pytasz o: www.facebook.com

                    ┌─────────┐
                    │  ROOT   │ "Kto ma .com?"
                    │   (.)   │
                    └────┬────┘
                         ↓
                    ┌─────────┐
                    │   TLD   │ "Kto ma facebook.com?"
                    │  (.com) │
                    └────┬────┘
                         ↓
                    ┌──────────┐
                    │ FACEBOOK │ "www to 157.240.1.35"
                    │  (auth)  │
                    └──────────┘
```


### P5: Podsieci - prosty przykład

```
Masz sieć: 192.168.1.0/24 (256 adresów)
Chcesz podzielić na 4 podsieci:

192.168.1.0/26   → .0 - .63   (64 adresy, 62 dla hostów)
192.168.1.64/26  → .64 - .127
192.168.1.128/26 → .128 - .191  
192.168.1.192/26 → .192 - .255

/24 → /26 = 2 bity więcej na sieć = 2² = 4 podsieci
```


---

## 📡 BLOK BEZPRZEWODOWY

### P1: Wzór Friisa - co wpływa na zasięg?

```
        Moc_nadawana × Zysk_anten × (długość_fali)²
Moc_odebrana = ─────────────────────────────────────
                         (4π × odległość)²
```

**Po ludzku:**
1. **Większa moc nadawania** → dalszy zasięg
2. **Lepsza antena (kierunkowa)** → dalszy zasięg
3. **Niższa częstotliwość** → dalszy zasięg (dlatego 2.4 GHz dociera dalej niż 5 GHz!)
4. **Dwukrotna odległość** → 4x słabszy sygnał (kwadrat!)


### P2: FDMA vs TDMA vs CDMA

```
Wyobraź sobie 4 osoby chcące rozmawiać jednocześnie:

FDMA (podział częstotliwości):
"Każdy dostaje swoje radio FM"
├─ Radio 100 MHz ─ Osoba A
├─ Radio 101 MHz ─ Osoba B  
├─ Radio 102 MHz ─ Osoba C
└─ Radio 103 MHz ─ Osoba D

TDMA (podział czasu):
"Jedno radio, każdy mówi po kolei"
├─ 0:00-0:15 ─ Osoba A
├─ 0:15-0:30 ─ Osoba B
├─ 0:30-0:45 ─ Osoba C
└─ 0:45-1:00 ─ Osoba D

CDMA (kody):
"Wszyscy mówią naraz, ale innymi językami"
Każdy ma swój kod, odbiornik filtruje właściwy
```

| Metoda | Używane w |
|--------|-----------|
| FDMA | Stare radia, TV analogowa |
| TDMA | GSM (2G) |
| CDMA | 3G |
| OFDMA | LTE, WiFi 6 |


### P3: Dlaczego komórki w telefonii komórkowej?

```
JEDEN NADAJNIK:                    SYSTEM KOMÓRKOWY:
                                   
     📡 Słaby zasięg                  📡    📡
      ↓ na obrzeżach                   ↓      ↓
   ┌──────────┐                     ┌───┬───┬───┐
   │          │                     │ A │ B │ C │
   │     x    │ ← martwe strefy     ├───┼───┼───┤
   │          │                     │ D │ E │ F │ ← wszędzie
   └──────────┘                     └───┴───┴───┘   zasięg!

BONUS: Te same częstotliwości można używać w odległych komórkach!
       (cellular reuse)
```


### P4: Handover (przełączanie między stacjami)

```
Jedziesz samochodem i rozmawiasz przez telefon:

     Komórka A              Komórka B
        📡                     📡
         \                     /
          \     🚗→          /
           ↘    /          ↙
             ↘/         ↙
              (handover!)
              
1. Telefon mierzy sygnał A i B
2. Gdy B silniejszy → telefon informuje sieć
3. Sieć przekazuje połączenie do B
4. Ty nawet nie zauważasz!
```


### P5: FDD vs TDD

```
FDD (Frequency Division Duplex):
- Wysyłasz na jednej częstotliwości
- Odbierasz na innej
- Jak dwa pasy autostrady - każdy w swoją stronę
  
  Pasmo 1920 MHz ←───── upload
  Pasmo 2110 MHz ─────→ download

TDD (Time Division Duplex):  
- Ta sama częstotliwość, ale na zmianę
- Jak most jednopasmowy z sygnalizacją
  
  │ upload │ download │ upload │ download │
  └────────┴──────────┴────────┴──────────┘
          czas →
```

---

## 📋 Szybka ściąga na egzamin

### Numery portów (musisz znać!)
| Port | Protokół | Co robi |
|------|----------|---------|
| 20, 21 | FTP | Pliki |
| 22 | SSH | Bezpieczny terminal |
| 23 | Telnet | Niezabezpieczony terminal |
| 25 | SMTP | Wysyłanie maili |
| 53 | DNS | Nazwy domenowe |
| 80 | HTTP | Strony WWW |
| 443 | HTTPS | Strony WWW szyfrowane |

### Prywatne zakresy IP
- `10.0.0.0/8` - wielkie firmy  
- `172.16.0.0/12` - średnie sieci
- `192.168.0.0/16` - sieci domowe

### Wzory
```
Przepustowość = Ilość_danych / Czas

Opóźnienie_propagacji = Odległość / Prędkość_w_medium

Liczba_hostów = 2^(32-maska) - 2

Nyquist: f_próbkowania ≥ 2 × f_max_sygnału
```

### Skróty do zapamiętania
| Skrót | Rozwinięcie |
|-------|-------------|
| TCP | Transmission Control Protocol (niezawodny) |
| UDP | User Datagram Protocol (szybki) |
| IP | Internet Protocol (adresowanie) |
| MAC | Media Access Control (adres sprzętowy) |
| NAT | Network Address Translation |
| DHCP | Dynamic Host Configuration Protocol |
| ARP | Address Resolution Protocol (IP → MAC) |
| DNS | Domain Name System |
| HTTP | HyperText Transfer Protocol |
| HTTPS | HTTP Secure (z szyfrowaniem) |

---

## 💡 Porady na egzamin

1. **Warstwy** - pamiętaj kolejność: Fizyczna → Łącza → Sieci → Transportu → Aplikacji
2. **TCP vs UDP** - TCP = niezawodny (strony, pliki), UDP = szybki (gry, stream)
3. **Switch vs Router** - switch = MAC (warstwa 2), router = IP (warstwa 3)
4. **Prywatne IP** - 10.x, 172.16-31.x, 192.168.x
5. **DNS** - Root → TLD → Authoritative

---

*Powodzenia na egzaminie! 🍀*

*Pamiętaj: teleinformatyka to nie magia, to po prostu komputery gadające do siebie według ustalonych zasad.*
