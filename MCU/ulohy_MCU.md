## Úlohy k MCU


---
>**U klasifikovaných úloh nejde jen o jejich mechanické vypracování, ale především o porozumění logice programu, správné elektrotechnické zapojení, diagnostiku chyb a správné používání odborných pojmů.**
> U úloh můžete vypracovat bonusové otázky označené :star2: a ověřit si pokročilé inženýrské souvislosti. Případně si můžete zadání rozšířit a poupravit. Nezapomeňte si pak říct o odměnu.
---

### 3. Digitální vstup a neblokující řízení LED na MCU (průvodce)

*Časová dotace: 15 minut | :bangbang: Klasifikovaná úloha ve stylu průvodce s postupným doplňováním kódu*

> **Použitá platforma** Raspberry Pi Pico W (čip RP2040)/Raspberry Pi Pico 2 W (čip RP2350), 
> **programovací jazyk** MicroPython (pro CircuitPython, Arduino language - C++, případně jiný jazyk je třeba přemigrovat příklad a zvolit vhodný simulátor nebo IDE), 
> **webový simulátor**, např. [Wokwi.com](https://wokwi.com/), 
> nebo **IDE** (např. Thonny...) **a fyzický vývojový kit s potřebnými součástkami**.

<!--
Další simulátory
https://youtu.be/_HsZzkSYao0?si=dEr8ZAH__jxF9Y1n
https://velxio.dev/
https://app.cirkitdesigner.com/
-->

**Cíl úlohy:** Zapojit indikační LED a ovládací tlačítko. Nejprve demonstrovat kritickou nevhodnost blokujícího čekání `time.sleep()`, a následně program přepsat na deterministické neblokující časování pomocí vnitřního hardwarového časovače `time.ticks_ms()`.

#### Krok 1 – Hardwarová konfigurace
1. V simulátoru nebo IDE založte projekt pro **Raspberry Pi Pico W (MicroPython)**.
2. V simulátoru nebo na nepájivém poli zapojte svítivou LED s odporem $220\ \Omega$ na **GPIO15** (katoda na GND, viz [zapojení LED](DO.md) kladná logika).
3. Připojte tlačítko mezi **GPIO14** a **GND** (využijeme vnitřní `Pin.PULL_UP`, viz [zapojení tlačítka](DI.md)).

#### Krok 2 – Analýza fatální chyby s blokující funkcí `sleep()` (4 min)
Prohlédněte si následující blokující kód:

```python
# UKÁZKA ŠPATNÉ PRAXE – Blokující čekání time.sleep()
from machine import Pin
import time

led = Pin(15, Pin.OUT)
button = Pin(14, Pin.IN, Pin.PULL_UP)

while True:
    # LED bliká s periodou 2 sekundy
    led.on()
    time.sleep(1.0)   # ⚠️ CPU zamrzne v čekací smyčce
    led.off()
    time.sleep(1.0)   # ⚠️ CPU opět zamrzne

    # Dotaz na tlačítko se provede pouze 1x za 2 sekundy po dobu pár mikrosekund!
    if button.value() == 0:
        print("Tlačítko bylo zachyceno!")
```

*Didaktická otázka:* Spusťte kód a stiskněte tlačítko na krátkou dobu (např. 200 ms). Co se stane a proč je tento přístup v průmyslovém řízení nepřípustný?
`...`

#### Krok 3 – Doplňovačka: Neblokující smyčka s `ticks_ms()` a `ticks_diff()` (5 min)
Upravte kód tak, aby procesor obsluhoval tlačítko nepřetržitě v každém průchodu hlavní smyčky a časování LED bylo řízeno diferenciálním odpočtem systémového času.

Doplňte chybějící části kódu označené `???`:

```python
# SPRÁVNÉ ŘEŠENÍ – Neblokující časovač
from machine import Pin
import time

led = Pin(15, Pin.OUT)
button = Pin(14, Pin.IN, Pin.PULL_UP)

BLINK_INTERVAL_MS = 500  # Interval přepnutí stavu LED (500 ms)
last_blink_time = time.ticks_ms()
prev_button = 1          # Předchozí stav tlačítka (1 = uvolněno)

while True:
    now = time.ticks_ms()

    # 1. Časovaná neblokující obsluha LED:
    if time.ticks_diff(now, last_blink_time) >= BLINK_INTERVAL_MS:
        led.???()                # 💡 DOPLŇTE: metoda pro změnu stavu pinu (toggle)
        last_blink_time = ???    # 💡 DOPLŇTE: aktualizace referenčního času

    # 2. Okamžitá odezva na stisknutí tlačítka (bez zpoždění):
    #    Reagujeme jen na změnu stavu, jinak by se text vypisoval po celou dobu stisku.
    button_state = button.value()
    if button_state != prev_button and button_state == ???:  # 💡 DOPLŇTE: logická úroveň při stisku s pull-up (0 nebo 1)
        print("Okamžitá detekce stisku bez blokování!")
    prev_button = button_state
```

*Vaše doplnění:*
- Metoda pro změnu stavu: `led.` `...` `()`
- Aktualizace referenční proměnné: `last_blink_time =` `...`
- Testovaná hodnota při sepnutí na zem: `button_state ==` `...`

<details>
<summary> :bulb: Nápověda v jazyce C++ (Arduino Core): </summary>
<p>V Arduino jazyce odpovídá MicroPython funkci <code>ticks_ms()</code> funkce <code>millis()</code> a neblokující podmínka vypadá takto: <code>if (millis() - previousMillis >= interval) { previousMillis = millis(); digitalWrite(ledPin, !digitalRead(ledPin)); }</code>.</p>
</details>

#### Krok 4 – Vzájemné testování (Peer testing protokol) (3 min)
Vyměňte si odkaz na simulátor se sousedním studentem, případně HW (Student A testuje projekt Studenta B):

| Číslo testu | Testovací scénář testera | Očekávané chování systému | Zjištěný stav testerem | Splněno (OK / Chyba) |
| :--- | :--- | :--- | :--- | :--- |
| **T1.1** | Klidový stav bez dotyku tlačítka | LED nepřetržitě pravidelně bliká (perioda 1 s) | `...` | `[ ]` |
| **T1.2** | Rychlý trojitý klik na tlačítko | Každý stisk vyvolá okamžitý výpis do konzole (kvůli zákmitům i více než jeden, viz úloha 4) | `...` | `[ ]` |
| **T1.3** | Trvalé držení stisknutého tlačítka | Blikání LED se nesmí zastavit ani zpomalit | `...` | `[ ]` |

> ⚠️ **Častá chyba začátečníků:** Zapomenutí aktualizace proměnné `last_blink_time = now`. V takovém případě podmínka po uplynutí prvního intervalu platí v každém dalším cyklu a LED začne kmitat na frekvenci cyklu smyčky (desítky kHz), což lidské oko vnímá pouze jako trvalý poloviční svit.

> :key: **Vysvětlení pojmů a odborné zdroje:**
> - **IDE**: (Integrated Development Environment, česky _integrované vývojové prostředí_) je program, který na jednom místě sdružuje všechno, co potřebujete k psaní a nahrávání programů do mikrokontroléru.
> - **Deterministický běh smyčky (Super-loop architecture):** Mikrokontrolér má jednu nekonečnou smyčku, která pořád dokola dělá totéž: zjistí, co se děje (zmáčkl někdo tlačítko? jaká je teplota?), a podle toho zareaguje. Je to jako hlídač, který neustále obchází budovu a kontroluje jedny dveře za druhými. „**Deterministický**” znamená, že každý průchod smyčkou trvá vždy zhruba stejně dlouho a předem víme, za jak dlouho se na všechno dostane. Aby mikrokontrolér nic nezmeškal (třeba krátký stisk tlačítka), musí být jeden průchod velmi rychlý, jen zlomek milisekundy.
> - **Přetečení čítače (Timer Wrap-around):** Funkce `time.ticks_diff()` správně ošetřuje přetečení hodnoty `ticks_ms()`. Ta má na Pico rozsah 30 bitů a počítá milisekundy, takže přeteče přibližně každých 12,4 dne ($2^{30}$ ms). Mikrosekundová `ticks_us()` přeteče už asi za 17,9 minuty.
>   *MicroPython documentation: time – time related functions* [online]. 2025 [cit. 2026-10-14]. Dostupné z: https://docs.micropython.org/en/latest/library/time.html

:star2: **Bonusová otázka k úloze 3:**
Co by se stalo, kdybychom namísto konstrukce `time.ticks_diff(now, last_time) >= INTERVAL` použili pouhé matematické porovnání `now - last_time >= INTERVAL` v okamžiku, kdy systémový čítač přeteče z maximální hodnoty zpět na nulu?

*Vaše odpověď:*
`...`

---

### 4. Softwarové potlačení zákmitů kontaktů (Debouncing) a čítač událostí

*Časová dotace: 15 minut | :bangbang: Klasifikovaná úloha - průvodce s praktickým rozborem mechanických chyb*

> **Průmyslová paralela:** V průmyslových třídicích linkách s mechanickými koncovými spínači nebo relé způsobují zákmity kontaktů falešné vícenásobné načtení výrobků, což vede k rozpadu synchronizace taktu dopravníku nebo chybnému vyřazení kusů.

**Cíl úlohy:** Prozkoumat jev mechanických zákmitů (contact bounce), změřit chybovost surového čtení pinu a naprogramovat deterministický softwarový debouncing pomocí časového filtru bez zpoždění odezvy.

```
Fyzické sepnutí tlačítka:
Signál na pinu: 111110100100000000000000 (zákmity trvající typicky 5 až 20 ms)
                          <-- 20 ms -->
Požadovaný signál: 1111111110000000000000000 (čistá sestupná hrana)
```

#### Krok 1 – Zkouška surového vstupu bez filtru (4 min)
Spusťte program, který při každé detekci sestupné hrany (přechod 1 → 0) okamžitě inkrementuje čítač:

```python
# Program BEZ debouncingu
from machine import Pin
import time

btn = Pin(14, Pin.IN, Pin.PULL_UP)
count = 0
prev_state = 1

while True:
    current_state = btn.value()
    # Detekce sestupné hrany (uvolněno -> stisknuto):
    if prev_state == 1 and current_state == 0:
        count += 1
        print(f"Detekovan stisk cislo: {count}")
    prev_state = current_state
    time.sleep_us(100) # Rychlé vzorkování
```

Proveďte na reálném tlačítku (nebo v simulátoru) přesně 10 zřetelných mechanických stisků a zapište výsledek:
- Počet fyzických stisků: `10`
- Zobrazený počet stisků v konzoli: `...`
- Rozdíl způsobený mechanickými zákmity: `...`

#### Krok 2 – Implementace filtru potlačení zákmitů (Doplňovačka) (6 min)
Doplňte časovou podmínku `DEBOUNCE_DELAY_MS = 30`, která ignoruje změny stavu po dobu 30 ms od první detekované platné hrany:

```python
from machine import Pin
import time

btn = Pin(14, Pin.IN, Pin.PULL_UP)
count = 0
prev_state = 1
last_debounce_time = 0
DEBOUNCE_DELAY_MS = ???   # 💡 DOPLŇTE: typická filtrační doba v ms (doporučeno 30)

while True:
    now = time.ticks_ms()
    current_state = btn.value()

    # Kontrola změny stavu:
    if current_state != prev_state:
        # Zkoumáme, zda uplynul dostatečný čas od posledního platného přechodu:
        if time.ticks_diff(now, last_debounce_time) > DEBOUNCE_DELAY_MS:
            if current_state == 0:  # Potvrzený platný stisk na GND
                count += 1
                print(f"[FILTROVANO] Potvrzeny platny stisk #{count}")
            last_debounce_time = ???    # 💡 DOPLŇTE: uložení aktuálního času
        prev_state = ???                # 💡 DOPLŇTE: aktualizace předchozího stavu
```

*Vaše doplnění:*
- Nastavená filtrační konstanta: `DEBOUNCE_DELAY_MS =` `...`
- Aktualizace času filtru: `last_debounce_time =` `...`
- Uložení předchozího stavu: `prev_state =` `...`

<details>
<summary> :bulb: Nápověda v jazyce ST pro PLC (Funkční blok TOF): </summary>
<p>V PLC systémech se debouncing řeší zapojením funkčního bloku zpožděného odpadu <code>TOF</code> s parametrem <code>PT := T#30ms</code>. Vstupem je syrový signál <code>DI</code> a výstupem je stabilizovaný signál bez zákmitů.</p>
</details>

<details>
<summary> :sparkles: :bulb: Nápověda pro MCU a IoT (Debouncing v C++ / Arduino Core): </summary>
<p>V programování jednočipů v C++ (např. Arduino pro RP2040 nebo ESP32) se zákmity řeší pomocí <code>millis()</code> bez blokování. Tato varianta se od kroku 2 liší: nový stav přijme, až když se vstup po dobu <code>debounceDelay</code> nezmění:</p>
<pre><code class="language-cpp">if (reading != lastButtonState) {
    lastDebounceTime = millis();
}
if ((millis() - lastDebounceTime) > debounceDelay) {
    if (reading != buttonState) {
        buttonState = reading;
        if (buttonState == LOW) {
            count++;
        }
    }
}
lastButtonState = reading;
</code></pre>
<p>Základním pravidlem je neblokovat běh procesoru funkcí <code>delay()</code>, aby systém stíhal další úlohy (např. měření senzorů nebo síťovou komunikaci).</p>
</details>

#### Krok 3 – Vzájemný test a verifikace filtru (5 min)
Protokol testera (otestujte spolužákův program):

| Zkouška  | Akce testera                                              | Očekávaný přírůstek čítače        | Skutečně zaznamenaný přírůstek | Výsledek             |
| :------- | :-------------------------------------------------------- | :-------------------------------- | :----------------------------- | :------------------- |
| **T2.1** | 10x pomalý stisk tlačítka                                 | Přesně +10                        | `...`                          | `[ ] OK`<br>`[ ] KO` |
| **T2.2** | Nastavení `DEBOUNCE_DELAY_MS = 300` a rychlý dvojklik (do 300 ms) | Pouze +1 (druhý stisk ignorován) | `...`                          | `[ ] OK`<br>`[ ] KO` |
| **T2.3** | Nastavení neadekvátní filtrace `DEBOUNCE_DELAY_MS = 2000` | Reaguje maximálně 1x za 2 sekundy | `...`                          | `[ ] OK`<br>`[ ] KO` |

> ⚠️ **Častá chyba v zapojení a návrhu:** Použití softwarového debouncingu na bezpečnostních vstupech rychlých optických závor nebo enkodérů otáček motoru. Filtrační zpoždění 30 ms by při frekvenci 1 kHz zcela zlikvidovalo měřený signál! Tam se používá hardwarový RC filtr s Schmittovým klopným obvodem.

> :key: **Vysvětlení pojmů a odborné zdroje:**
> - **Zákmity mechanických kontaktů (Contact Bounce):** Děj způsobený pružností mechanických plíšků kontaktů, kdy dochází k opakovanému rozpojování obvodu s frekvencemi stovek Hz až desítek kHz.
> - **Mechanické zákmity vs. Vzorkovací frekvence smyčky:** Pokud mikrokontrolér prochází smyčku s periodou desítek mikrosekund, mechanické sepnutí kontaktu (trvající desítky ms) zachytí jako sérii desítek rychlých náběžných a sestupných hran.
> - **Softwarový debouncing v MicroPythonu:** Princip časového okna (doba necitlivosti). Proměnná `last_debounce_time` drží časové razítko poslední platné změny. Jakákoli další změna nastalá dříve než za nastavený interval `DEBOUNCE_DELAY_MS` (typicky 20–50 ms) je filtrem ignorována.
> - **Hardwarový debouncing pro mikrokontroléry:** Zapojení dolnofrekvenčního RC článku přímo před GPIO pin (např. rezistor $10\text{ k}\Omega$ a kondenzátor $1\ \mu\text{F}$ s časovou konstantou $\tau = R \cdot C = 10\text{ ms}$, srovnatelnou s délkou zákmitů). V kombinaci s vnitřním Schmittovým klopným obvodem pinu RP2040 se hrany vyhladí bez jakéhokoliv softwarového zatížení procesoru.
>   GANSSLE, Jack. *A Guide to Debouncing* [online]. Baltimore: The Ganssle Group, 2004, rev. 2008 [cit. 2026-10-26]. Dostupné z: http://www.ganssle.com/debouncing.htm

:star2: **Bonusová otázka k úloze 4:**
Jaké součástky a v jakém zapojení musíte přidat k tlačítku, pokud chcete zákmity odstranit čistě **hardwarovou cestou**, aniž by procesor musel spotřebovávat výpočetní čas na softwarový debouncing?

*Vaše odpověď:*
`...`

---

### 5. Časové sekvenční řízení: Dopravní semafor jako konečný stavový automat (FSM)

*Časová dotace: 20–25 minut | :bangbang: Klasifikovaná úloha - komplexnější úloha ve stylu průvodce*

> **Průmyslová paralela:** Sekvenční řízení technologických celků (např. automatická mycí linka, dávkování chemického reaktoru, přepínání hvězda-trojúhelník u asynchronního motoru) se v praxi projektuje výhradně jako deterministický stavový automat (Finite State Machine – FSM) v souladu s normou ISA-88.

**Cíl úlohy:** Sestavit program pro řízení přechodu pro chodce. Systém pracuje ve standardním cyklu a reaguje na stisk tlačítka chodce s garancí minimální doby zelené pro automobily.

#### Krok 1 – Návrh stavového automatu (FSM) (5 min)
Systém má 4 stavy. Doplňte tabulku stavů a logických úrovní na výstupech ($1 = \text{svítí}, 0 = \text{nesvítí}$):

| Název stavu | Popis situace na křižovatce | Červená AUTA | Žlutá AUTA | Zelená AUTA | Červená CHODCI | Zelená CHODCI | Doba trvání stavu |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `S_AUTA_VOLNO` | Auta jedou, chodec čeká | `0` | `0` | `1` | `1` | `0` | Min. 5 s a zároveň čeká na stisk tlačítka |
| `S_AUTA_POZOR` | Příprava aut na zastavení | `...` | `...` | `...` | `...` | `...` | Pevně 2 sekundy |
| `S_CHODCI_VOLNO` | Auta stojí, chodec přechází | `...` | `...` | `...` | `...` | `...` | Pevně 5 sekund |
| `S_VYKLIZENI` | Vyklizení přechodu (červená všem) | `1` | `0` | `0` | `1` | `0` | Pevně 2 sekundy |

#### Krok 2 – Implementace neblokujícího stavového automatu (12 min)
> ⚠️ **Před zapojením:** GPIO14 je v této úloze výstup a tlačítko je na GPIO15, v úlohách 3 a 4 to bylo obráceně. Tlačítko z GPIO14 odpojte, jinak by jeho stisk zkratoval výstup na zem. Každou LED zapojte přes rezistor $220\ \Omega$.

Doplňte chybějící části kódu stavového automatu v MicroPythonu:

```python
from machine import Pin
import time

# Definice výstupních pinů semaforu:
led_car_r = Pin(10, Pin.OUT)
led_car_y = Pin(11, Pin.OUT)
led_car_g = Pin(12, Pin.OUT)
led_ped_r = Pin(13, Pin.OUT)
led_ped_g = Pin(14, Pin.OUT)
btn_pedal = Pin(15, Pin.IN, Pin.PULL_UP)

# Pomocná funkce pro nastavení světel:
def set_lights(car_r, car_y, car_g, ped_r, ped_g):
    led_car_r.value(car_r)
    led_car_y.value(car_y)
    led_car_g.value(car_g)
    led_ped_r.value(ped_r)
    led_ped_g.value(ped_g)

# Proměnné stavového automatu:
state = "S_AUTA_VOLNO"
state_start_time = time.ticks_ms()
pedestrian_waiting = False

while True:
    now = time.ticks_ms()
    elapsed = time.ticks_diff(now, state_start_time)

    # Čtení požadavku chodce (během žluté a zelené pro chodce se nepřijímá,
    # jinak by držené tlačítko vyvolalo druhou zelenou):
    if btn_pedal.value() == 0 and state in ("S_AUTA_VOLNO", "S_VYKLIZENI"):
        pedestrian_waiting = True

    # Vyhodnocení stavů automatu:
    if state == "S_AUTA_VOLNO":
        set_lights(0, 0, 1, 1, 0)
        # Podmínka přechodu: stisknuto tlačítko a auta jela minimálně 5 sekund
        if pedestrian_waiting and elapsed >= 5000:
            pedestrian_waiting = False
            state = "S_AUTA_POZOR"
            state_start_time = ???       # 💡 DOPLŇTE: reset časovače pro nový stav

    elif state == "S_AUTA_POZOR":
        set_lights(0, 1, 0, 1, 0)
        if elapsed >= ???:               # 💡 DOPLŇTE: doba žluté 2000 ms
            state = "S_CHODCI_VOLNO"
            state_start_time = now

    elif state == "S_CHODCI_VOLNO":
        set_lights(1, 0, 0, 0, 1)
        if elapsed >= 5000:
            state = "S_VYKLIZENI"
            state_start_time = now

    elif state == "S_VYKLIZENI":
        set_lights(1, 0, 0, 1, 0)
        if elapsed >= 2000:
            state = ???                  # 💡 DOPLŇTE: návratový stav pro auta
            state_start_time = now
```

*Vaše doplnění:*
- Reset časovače stavu: `state_start_time =` `...`
- Doba trvání žluté výstrahy: `elapsed >=` `...`
- Výchozí stav po vyklizení křižovatky: `state =` `...`

<details>
<summary> :bulb: Stavový automat a asynchronní architektura: </summary>
<p>V programování vestavných systémů a IoT se stavy automatu v MicroPythonu často definují jako celočíselné konstanty namísto textových řetězců, což šetří RAM a zrychluje porovnávání:</p>
<pre><code class="language-python">S_AUTA_VOLNO = const(0)
S_AUTA_POZOR = const(1)
S_CHODCI_VOLNO = const(2)
S_VYKLIZENI = const(3)
</code></pre>
<p>Klíčové je, že v žádném stavu nesmí být použita blokující funkce <code>time.sleep()</code>. Časové přechody jsou řízeny výhradně rozdílem systémového času <code>time.ticks_diff(now, state_start_time)</code>, takže procesor může mezitím kdykoliv zachytit stisk tlačítka chodce nebo odesílat telemetrická data přes Wi-Fi.</p>
</details>

#### Krok 3 – Protokol vzájemné oponentury (Peer testing) (5 min)
Tester ověří reakce modelu v simulátoru Wokwi:

| Testovací bod | Provedená akce testerem            | Očekávaná reakce programu                                         | Zjištěný stav testerem | Závěr                |
| :------------ | :--------------------------------- | :---------------------------------------------------------------- | :--------------------- | :------------------- |
| **T3.1**      | Bez stisku tlačítka po dobu 20 s   | Svítí trvale zelená pro auta, červená pro chodce                  | `...`                  | `[ ] OK`<br>`[ ] KO` |
| **T3.2**      | Okamžitý stisk ihned po náběhu     | Auta mají zelenou ještě garantovaných 5 s, teprve pak žlutá       | `...`                  | `[ ] OK`<br>`[ ] KO` |
| **T3.3**      | Bezpečnostní audit: kolize signálů | Ani v jednom stavu nesmí současně svítit zelená pro auta a chodce | `...`                  | `[ ] OK`<br>`[ ] KO` |

> ⚠️ **Kritická bezpečnostní chyba:** Pokud programátor zapomene zhasnout předchozí LED při přechodu do nového stavu, může nastat situace, kdy svítí zelená pro chodce i pro auta současně. V reálných řadičích křižovatek tuto situaci jistí nezávislý bezpečnostní hardwarový monitor napětí na žárovkách (Green Conflict Monitor), který při chybě okamžitě shodí křižovatku do blikající žluté.

> :key: **Vysvětlení pojmů a odborné zdroje:**
> - **Konečný stavový automat (Finite State Machine - FSM):** Model diskrétního řízení složený z konečného počtu stavů, přechodů mezi nimi a akcí. Zabraňuje nekonzistentním mezistavům programu.
>   Konečný automat. In: *Wikipedie: Otevřená encyklopedie* [online]. San Francisco (CA): Wikimedia Foundation, 2024 [cit. 2026-10-14]. Dostupné z: https://cs.wikipedia.org/wiki/Kone%C4%8Dn%C3%BD_automat
> - **Konečný stavový automat v Embedded systémech:** Způsob strukturování kódu do diskrétních stavů (`state`), v nichž se vykonávají pouze definované akce (např. nastavení výstupů funkcí `set_lights()`). Přechod do dalšího stavu nastává splněním tranzice (časový limit nebo událost z DI).
> - **Eliminace souběhu (Race Conditions):** Na rozdíl od blokujícího kódu s postupným voláním `sleep()` zaručuje stavový automat deterministické chování – procesor v každém okamžiku přesně ví, v jakém stavu se nachází, a nehrozí uvíznutí při externím podnětu.

:star2: **Bonusová otázka k úloze 5:**
Jak byste stavový automat rozšířili o noční režim, kdy semafor po obdržení signálu z nadřazeného systému (nebo po uplynutí reálného času z RTC) přejde do stavu trvale blikající žluté s frekvencí 1 Hz?

*Vaše odpověď:*
`...`

---
### 6. Čtení IoT senzoru teploty DS18B20 na 1-Wire sběrnici a časované vzorkování

*Časová dotace: 20–25 minut | :bangbang: Klasifikovaná úloha - průvodce prací s digitálními senzory a časovaným alarmem*

> **Průmyslová paralela:** V potravinářských chladírnách (HACCP) nebo rozvodnách VN je nepřípustné vyhlásit poplach při jednorázovém záchvěvu čidla způsobeném napěťovou špičkou. Používá se časová integrace: alarm se aktivuje pouze tehdy, pokud překročení kritické meze trvá nepřetržitě déle než stanovená doba (např. 15 sekund).

**Cíl úlohy:** Připojit digitální teplotní senzor DS18B20 k Raspberry Pi Pico W, vyčíst 64bitovou hardwarovou ROM adresu čidla a implementovat časovaný alarm s prodlevou.

```
       +3.3V o-------+
                     |
                    [4k7] Pull-up rezistor sběrnice 1-Wire
                     |
   GPIO28 o----------+-----> DATA (žlutý/bílý vodič DS18B20)
   
   +3.3V  o----------------> VDD  (červený vodič)
   GND    o----------------> GND  (černý vodič)
```

#### Krok 1 – Hardwarové zapojení sběrnice 1-Wire (4 min)
Sběrnice Dallas 1-Wire využívá výstup s otevřeným drainem (Open-Drain).
1. Připojte senzor DS18B20 k pinu **GPIO28**.
2. **Kritický krok:** Zapojte pull-up rezistor $4{,}7\text{ k}\Omega$ mezi pin **GPIO28** a napájení **+3,3 V**.
*Kontrolní otázka:* Co se stane se sběrnicí 1-Wire, pokud rezistor $4{,}7\text{ k}\Omega$ vynecháte?
`...`

#### Krok 2 – Doplňovačka: Čtení senzoru a časovaný alarm (12 min)
Doplňte chybějící volání knihoven a časové parametry:

```python
import machine
import onewire, ds18x20
import time

# 1. Inicializace sběrnice 1-Wire na pinu GPIO28:
ow_pin = machine.Pin(28)
ds_sensor = ds18x20.DS18X20(onewire.OneWire(ow_pin))

# Vyhledání všech unikátních čipů na sběrnici:
roms = ds_sensor.scan()
if not roms:
    print("CHYBA: Zadny senzor DS18B20 nebyl nalezen! Zkontrolujte pull-up rezistor.")
    raise SystemExit
print("Nalezen senzor s ROM:", [hex(b) for b in roms[0]])

alarm_led = machine.Pin(15, machine.Pin.OUT)

TEMP_LIMIT = 28.0           # Kritická teplota ve stupních Celsia
SAMPLE_INTERVAL_MS = 2000   # Měření každé 2 sekundy
CONVERT_MS = 750            # Doba AD převodu při 12bitovém rozlišení
ALARM_PERSIST_MS = 6000     # Teplota musí být překročena nepřetržitě 6 sekund

last_sample_time = time.ticks_ms()
converting = False          # Probíhá převod v čidle?
temp_exceeded_start = None  # Čas, kdy teplota poprvé překročila mez
alarm_active = False        # Poplach už byl vyhlášen?

while True:
    now = time.ticks_ms()

    # Periodické spuštění konverze (bez čekání):
    if not converting and time.ticks_diff(now, last_sample_time) >= SAMPLE_INTERVAL_MS:
        # Zahájení měření v čidle:
        ds_sensor.???()                     # 💡 DOPLŇTE: metoda convert_temp()
        last_sample_time = now
        converting = True

    # Čtení výsledku, jakmile je převod hotový:
    if converting and time.ticks_diff(now, last_sample_time) >= CONVERT_MS:
        converting = False
        current_temp = ds_sensor.???(roms[0]) # 💡 DOPLŇTE: metoda read_temp()
        print(f"Aktualni teplota: {current_temp:.2f} °C")

        # Časová analýza alarmu:
        if current_temp > TEMP_LIMIT:
            if temp_exceeded_start is None:
                temp_exceeded_start = now   # Záznam prvního překročení meze
                print("VAROVANI: Teplota prekrocena! Bezi overovaci cas...")
        else:
            temp_exceeded_start = ???       # 💡 DOPLŇTE: reset casovace pri navratu pod mez
            alarm_active = False
            alarm_led.off()

    # Vyhodnocení, zda překročení trvá požadovanou dobu ALARM_PERSIST_MS:
    if temp_exceeded_start is not None and not alarm_active:
        if time.ticks_diff(now, temp_exceeded_start) >= ALARM_PERSIST_MS:
            alarm_active = True             # Poplach vypíšeme jen jednou
            alarm_led.on()
            print("🚨 POPLACH: Teplota je trvale nad limitem!")
```

*Vaše doplnění:*
- Příkaz pro zahájení měření: `ds_sensor.` `...` `()`
- Příkaz pro přečtení teploty: `ds_sensor.` `...` `(roms[0])`
- Reset časovače překročení teploty: `temp_exceeded_start =` `...`

<details>
<summary> :bulb: Časová integrace alarmu a IoT telemetrie: </summary>
<p>V mikrokontrolérech a IoT aplikacích se naměřená hodnota neposílá na cloud (MQTT / REST API) při každém záchvěvu. Kód implementuje dva časovače bez blokování smyčky:</p>
<ol>
  <li><strong>Vzorkovací interval (Sample Interval):</strong> Pravidelné čtení hodnoty každé 2 s funkcí <code>time.ticks_diff(now, last_sample_time)</code>.</li>
  <li><strong>Zpožděné vyhlášení alarmu (Alarm Persistence, v PLC blok TON):</strong> Proměnná <code>temp_exceeded_start</code> zaznamená první okamžik překročení limitu. Teprve po setrvání nad mezí déle než 6 s se rozsvítí indikační LED a odešle se varovná zpráva (např. MQTT zpráva do Home Assistantu). Pokud teplota klesne dříve, časovač se resetuje na <code>None</code>.</li>
</ol>
</details>

#### Krok 3 – Protokol vzájemného přezkoušení (Peer testing) (5 min)
Tester otestuje funkčnost v simulátoru Wokwi (kde lze kliknutím na DS18B20 plynule měnit teplotu jezdcem):

| Krok testu | Činnost testera                                             | Očekávané chování systému                                   | Naměřená odezva | Hodnocení            |
| :--------- | :---------------------------------------------------------- | :---------------------------------------------------------- | :-------------- | :------------------- |
| **T4.1**   | Nastavení teploty na 25 °C                                  | LED alarmu nesvítí                                          | `...`           | `[ ] OK`<br>`[ ] KO` |
| **T4.2**   | Zvýšení teploty na 32 °C po dobu 3 sekund a návrat na 25 °C | Poplach se nesmí aktivovat (krátkodobý výkyv ignorován)     | `...`           | `[ ] OK`<br>`[ ] KO` |
| **T4.3**   | Trvalé zvýšení teploty na 32 °C                             | 6 sekund po výpisu VAROVANI se rozsvítí červená LED (od změny teploty nejvýše asi o 3 s později kvůli vzorkování a převodu) | `...`           | `[ ] OK`<br>`[ ] KO` |

> :key: **Vysvětlení pojmů a odborné zdroje:**
> - **Sběrnice 1-Wire:** Průmyslová asynchronní sběrnice vyvinutá firmou Dallas Semiconductor (nyní Analog Devices). Komunikuje po jediném datovém vodiči a zemi, každé zařízení má celosvětově unikátní 64bitové sériové číslo (ROM kód).
> - **Knihovní moduly `onewire` a `ds18x20`:** V MicroPythonu tvoří dvě vrstvy – `onewire` řídí přesné mikrosekundové časování bitů po sběrnici (bit-banging), zatímco `ds18x20` poskytuje vysokoúrovňové metody pro čtení teplotních datových registrů.
> - **Topologie sběrnice s otevřeným drainem (Open-Drain):** Pin čidla DS18B20 aktivně stahuje linku pouze k zemi (GND). Logickou úroveň 1 zajišťuje externí pull-up rezistor $4{,}7\text{ k}\Omega$ připojený na 3,3 V. MicroPython sice zapíná i vnitřní pull-up pinu, ten je ale slabý (desítky kΩ), takže bez externího rezistoru je komunikace nespolehlivá nebo selže. Simulátor Wokwi tuto závadu neukáže.
> - **Metoda `.convert_temp()` a doba převodu:** Odesílá všem čidlům příkaz ke spuštění interního převodu. Při 12bitovém rozlišení potřebuje integrovaný A/D převodník v senzoru dobu až 750 ms, teprve poté lze číst platná data metodou `.read_temp(rom)`.
>   ANALOG DEVICES. *DS18B20: Programmable Resolution 1-Wire Digital Thermometer* [online]. Rev. 6. Norwood (MA): Analog Devices, 2019 [cit. 2026-10-26]. Dostupné z: https://www.analog.com/media/en/technical-documentation/data-sheets/DS18B20.pdf

:star2: **Bonusová otázka k úloze 6:**
Proč vyžaduje převod teploty v senzoru DS18B20 při maximálním rozlišení 12 bitů dobu až 750 ms, zatímco čtení digitálních dat po sběrnici trvá jen řádově milisekundy? Jak se doba převodu změní při rozlišení 9 bitů a co tím ztratíme?

*Vaše odpověď:*
`...`

---

### 7. Lokální webový server na mikrokontroléru (Raspberry Pi Pico W / Pico 2 W)

*Časová dotace: 30–35 minut | :star2: Bonusová výzva pro pokročilé studenty*

V této úloze proměníte mikrokontrolér Raspberry Pi Pico W (nebo Pico 2 W) v samostatný vestavný HTTP webový server. Komunikace probíhá přímo v lokální síti LAN jako přímá komunikace **klient–server** (webový prohlížeč v PC nebo mobilu komunikuje napřímo s IP adresou mikrokontroléru, bez zprostředkovatele či cloudu).

#### Zadání úlohy:
1. Zapojte digitální senzor prostředí po sběrnici I2C a indikační akční člen (LED diodu).
2. Vytvořte ve standardním jazyce **MicroPython** jednoduchý a spolehlivý webový server.
3. Server po připojení klienta vrátí HTML stránku s aktuálními údaji ze senzoru (teplota a tlak/vlhkost) a ovládacími tlačítky pro sepnutí a rozepnutí světla.
4. Připravte se na **formativní obhajobu** – vysvětlete svými slovy pomocí odborných pojmů, jak zařízení funguje, jak probíhá síťová výměna a jaké jsou limity tohoto řešení.

#### Průvodce realizací (Krok za krokem):

##### Krok 1: Zapojení hardwaru
Propojte moduly s deskou Raspberry Pi Pico W podle následující tabulky:

| Komponenta                                                     | Vývod modulu   | Pin na Pico W      | Označení na desce | Popis funkce                                              |
| :------------------------------------------------------------- | :------------- | :----------------- | :---------------- | :-------------------------------------------------------- |
| **Senzor BMP280** *(teplota, tlak)* / **BME280** *(+ vlhkost)* | `VCC`          | Pin 36             | `3V3 (OUT)`       | Napájení 3,3 V                                            |
|                                                                | `GND`          | Pin 38             | `GND`             | Společná zem                                              |
|                                                                | `SDA`          | Pin 6              | `GP4`             | Datová linka sběrnice I2C0                                |
|                                                                | `SCL`          | Pin 7              | `GP5`             | Hodinová linka sběrnice I2C0                              |
| **Světlo / Indikace** *(výstup)*                               | Anoda LED (+)  | Pin 20             | `GP15`            | Spínaný digitální výstup (přes rezistor 220–330 $\Omega$) |
|                                                                | Katoda LED (-) | Pin 23 / libovolný | `GND`             | Zem LED diody                                             |

> :information_source: **Vysvětlení k ovládání reálného světla:**
> Výstupní GPIO pin mikrokontroléru (RP2040) dodá nejvýše 12 mA a všechny piny dohromady nejvýše 50 mA, což stačí pouze na malou indikační LED diodu. Pokud chcete spínat reálné osvětlení (např. 12V LED pásek nebo 230V lampičku), připojuje se pin `GP15` na řídicí vstup `IN` tranzistorového spínače nebo **reléového modulu s optočlenem**. Relé zajistí galvanické oddělení a bezpečně sepne potřebný výkon.

##### Krok 2: Příprava knihovny senzoru v MicroPythonu
Pro měření senzorem BMP280 využijte standardní ověřenou knihovnu `bmp280.py` (komunitní knihovna [micropython-bmp280](https://github.com/dafvid/micropython-bmp280), soubor `bmp280.py` uložte do kořene souborového systému na Pico W). Knihovna předpokládá I2C adresu `0x76`. Má-li váš modul adresu `0x77`, použijte `BMP280(i2c, addr=0x77)`. Senzor BME280 vyžaduje jinou knihovnu. Ve Wokwi BMP280 není, použijte tam BMP180 a jeho knihovnu.

##### Krok 3: Zdrojový kód webového serveru (`main.py`)
Nahrajte do mikrokontroléru následující program:

```python
import network
import socket
import time
from machine import Pin, I2C
from bmp280 import BMP280  # Standardní ověřená knihovna pro BMP280

# 1. Konfigurace Wi-Fi
SSID = "Vase_WiFi_Nazev"
PASSWORD = "Vase_Heslo"

# 2. Inicializace hardware
led = Pin(15, Pin.OUT)
led.value(0)  # Výchozí stav: vypnuto

# Inicializace sběrnice I2C0 (SDA=GP4, SCL=GP5)
i2c = I2C(0, sda=Pin(4), scl=Pin(5), freq=100000)
try:
    sensor = BMP280(i2c)
    print("Senzor BMP280 uspesne nalezen.")
except Exception as e:
    print("Chyba inicializace BMP280:", e)
    sensor = None

# 3. Připojení k lokální síti
wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect(SSID, PASSWORD)

print("Pripojuji k Wi-Fi...", end="")
while not wlan.isconnected():
    time.sleep(0.5)
    print(".", end="")

ip_adresa = wlan.ifconfig()[0]
print("\nPripojeno! Otevri v prohlizeci adresu: http://" + ip_adresa)

# 4. Spuštění TCP socketu pro HTTP server
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(('', 80))  # Standardní HTTP port 80
s.listen(5)

# 5. Hlavní obslužná smyčka web serveru
while True:
    conn, addr = s.accept()
    # Přečtení příchozího HTTP požadavku. Prohlížeč může otevřít i spojení,
    # po kterém nic nepošle. Bez časového limitu by na něm server uvázl.
    conn.settimeout(2)
    try:
        request = conn.recv(1024).decode('utf-8')
    except (OSError, UnicodeError):
        request = ""
    if not request:
        conn.close()
        continue

    # Zpracování URL parametrů z GET požadavku
    if "GET /?svetlo=on" in request:
        led.value(1)
    elif "GET /?svetlo=off" in request:
        led.value(0)

    # Načtení dat ze senzoru
    if sensor:
        teplota = round(sensor.temperature, 1)
        tlak = round(sensor.pressure / 100, 1)  # Převod Pa na hPa
    else:
        teplota = "--"
        tlak = "--"

    stav_svetla = "ZAPNUTO" if led.value() == 1 else "VYPNUTO"

    # Sestavení HTML odpovědi
    html = f"""<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Pico W IoT Server</title>
    <style>
        body {{ font-family: Arial, sans-serif; text-align: center; margin-top: 40px; background: #f0f2f5; }}
        .card {{ background: white; padding: 25px; border-radius: 12px; display: inline-block; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }}
        .btn {{ display: inline-block; padding: 12px 24px; font-size: 16px; margin: 10px; border-radius: 6px; text-decoration: none; color: white; }}
        .btn-on {{ background: #28a745; }}
        .btn-off {{ background: #dc3545; }}
        .val {{ font-size: 24px; font-weight: bold; color: #007bff; }}
    </style>
</head>
<body>
    <div class="card">
        <h2>IoT Uzel Pico W</h2>
        <p>Teplota: <span class="val">{teplota} &deg;C</span></p>
        <p>Atmosfericky tlak: <span class="val">{tlak} hPa</span></p>
        <p>Stav svetla: <strong>{stav_svetla}</strong></p>
        <a href="/?svetlo=on" class="btn btn-on">Zapnout svetlo</a>
        <a href="/?svetlo=off" class="btn btn-off">Vypnout svetlo</a>
        <p><small><a href="/">Obnovit data</a></small></p>
    </div>
</body>
</html>"""

    # Odeslání HTTP hlavičky a obsahu stránky
    try:
        conn.sendall(b'HTTP/1.1 200 OK\r\nContent-Type: text/html; charset=utf-8\r\nConnection: close\r\n\r\n')
        conn.sendall(html.encode('utf-8'))
    except OSError as e:
        print("Spojeni preruseno:", e)
    conn.close()
```

#### Formativní ověření a reflexe (Otázky k obhajobě):

Vyplňte a při ústním hodnocení svými slovy vysvětlete:

1. **Hardware a mezní parametry:**
   - Proč nemůžeme přímo z pinu `GP15` mikrokontroléru napájet 12V LED pásek nebo 230V lampičku a jakou ochrannou a spínací funkci zde plní reléový modul nebo spínací FET tranzistor?
     - Vaše vysvětlení: `...`

2. **Princip HTTP komunikace a soketu:**
   - Co přesně se v síti stane, když v prohlížeči kliknete na tlačítko *Zapnout světlo*? Popište tok dat od odeslání HTTP GET požadavku přes metodu `recv()` v MCU až po odeslání stavového kódu `200 OK`.
     - Vaše vysvětlení: `...`

3. **Architektura klient–server a limity řešení:**
   - Proč se na tento web server nelze bezpečně připojit z mobilního telefonu přes mobilní data mimo domov/školu a jaká rizika by přineslo otevření portu 80 do veřejného internetu (*Port Forwarding*) bez šifrování HTTPS?
     - Vaše vysvětlení: `...`

> :key: **Vysvětlení pojmů a odborné zdroje:**
> - **Klient–server v lokální síti:** Přímá komunikace, při níž klient (prohlížeč) posílá požadavky a server (MCU) na ně odpovídá, bez nutnosti zprostředkujícího serveru na internetu.
> - **TCP Socket:** Koncový bod obousměrného síťového spojení definovaný kombinací IP adresy a čísla portu (např. `192.168.1.45:80`).
> - **Galvanické oddělení:** Elektrické rozpojení dvou obvodů (např. citlivé 3,3V logiky MCU a silového obvodu 230 V) pomocí optočlenu nebo cívky relé, které zamezuje průniku nebezpečného napětí.
>
> *Bibliografické citace dle ČSN ISO 690:*
> - Hypertext Transfer Protocol. *Wikipedie: Otevřená encyklopedie* [online]. San Francisco (CA): Wikimedia Foundation, 2024, 2024-09-02 [cit. 2026-09-20]. Dostupné z: https://cs.wikipedia.org/wiki/Hypertext_Transfer_Protocol
> - Berkeley sockets. *Wikipedia: The Free Encyclopedia* [online]. St. Petersburg (Florida): Wikimedia Foundation, 2024, 2024-07-15 [cit. 2026-09-20]. Dostupné z: https://en.wikipedia.org/wiki/Berkeley_sockets

<details>
<summary> :bulb: Tip k neblokujícímu provozu web serveru: </summary>
<p>Volání <code>s.accept()</code> ve výchozím nastavení zablokuje běh celého mikrokontroléru, dokud do prohlížeče nepřijde požadavek. Pokud potřebujete, aby mikrokontrolér mezitím autonomně měřil v čase nebo blikal LED diodou, nastavte krátký časový limit pomocí <code>s.settimeout(0.1)</code> (čekání pak trvá nejvýše 0,1 s) a obsluhu požadavku vložte do bloku <code>try - except OSError</code>.</p>
</details>

:star2: **Bonusová otázka k úloze 7:**
Proč je z hlediska přenosu dat a zatížení paměti mikrokontroléru vhodnější vytvořit z MCU pouze **REST API** vracející lehký řetězec ve formátu JSON (např. `{"teplota": 22.4}`) a vizuální HTML rozhraní načítat odjinud, než generovat celou HTML stránku přímo v paměti RAM procesoru?

*Vaše odpověď:*
`...`


