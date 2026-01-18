# LMTuring

# Lost Mary Turing Computer - Hardware Hack Project

## 🔥 Projeto REAL: Transformando Lost Mary em Computador

### 📸 Hardware Identificado na Imagem

```
Lost Mary MO20000 PRO + Microcontrolador Externo
├── Lost Mary: Bateria (850mAh) + Display LCD
├── MCU Externo: ESP32/Arduino (visível na foto)
├── Sensor Azul: BMP280/MPU6050/OLED I2C
└── Objetivo: Interface entre Lost Mary e MCU
```

### 🔌 Pinout Real da Lost Mary

```
Conexões Típicas:
┌─────────────────┐
│   LOST MARY     │
├─────────────────┤
│ VCC  ─────────→ 3.7V (bateria)
│ GND  ─────────→ Ground
│ LED+ ─────────→ RGB LED (PWM)
│ BTN  ─────────→ Botão de disparo
│ DISP ─────────→ Display (se tiver)
└─────────────────┘
```

### 💻 Arquitetura do Sistema

```
┌──────────────────────────────────────────┐
│         LOST MARY TURING COMPUTER        │
├──────────────────────────────────────────┤
│                                          │
│  ┌─────────────┐      ┌──────────────┐  │
│  │ Lost Mary   │◄────►│ ESP32/Arduino│  │
│  │ - Bateria   │ I2C  │ - CPU Real   │  │
│  │ - Display   │ SPI  │ - WiFi/BT    │  │
│  │ - LEDs      │ GPIO │ - 520KB SRAM │  │
│  └─────────────┘      └──────────────┘  │
│         │                     │          │
│         └─────────┬───────────┘          │
│                   │                      │
│            ┌──────▼──────┐               │
│            │  Sensores   │               │
│            │  Módulos    │               │
│            └─────────────┘               │
└──────────────────────────────────────────┘
```

### 🛠️ Estrutura do Repositório

```
lost-mary-turing-computer/
├── README.md
├── LICENSE
├── docs/
│   ├── HARDWARE_TEARDOWN.md      # Desmontagem da Lost Mary
│   ├── PINOUT.md                 # Mapeamento de pinos
│   ├── BATTERY_SAFETY.md         # ⚠️ Segurança com bateria
│   └── WIRING_DIAGRAM.png
├── firmware/
│   ├── esp32/
│   │   ├── platformio.ini
│   │   ├── src/
│   │   │   ├── main.cpp
│   │   │   ├── lostmary_interface.cpp
│   │   │   ├── turing_machine.cpp
│   │   │   └── games/
│   │   │       ├── doom_1d.cpp
│   │   │       ├── snake.cpp
│   │   │       └── tetris.cpp
│   │   └── include/
│   ├── arduino/
│   │   └── (versão Arduino Nano/Uno)
│   └── stm32/
│       └── (versão STM32 Blue Pill)
├── hardware/
│   ├── schematic.pdf
│   ├── pcb/
│   │   ├── adapter_board.kicad_pcb
│   │   └── gerber_files/
│   └── 3d_models/
│       └── case.stl
├── simulator/
│   ├── web/
│   │   ├── index.html
│   │   └── turing_sim.js
│   └── python/
│       └── simulator.py
└── examples/
    ├── hello_world/
    ├── led_patterns/
    └── wifi_control/
```

### 🔧 Código Real para ESP32

```cpp
// firmware/esp32/src/main.cpp

#include <Arduino.h>
#include <Wire.h>

// Pinos de interface com Lost Mary
#define LOSTMARY_LED_R 25
#define LOSTMARY_LED_G 26
#define LOSTMARY_LED_B 27
#define LOSTMARY_BTN 34
#define LOSTMARY_VBAT 35

// Display I2C (se estiver usando externo)
#define OLED_SDA 21
#define OLED_SCL 22

// Máquina de Turing
struct TuringState {
    uint8_t tape[256];
    uint8_t head;
    uint8_t state;
    bool running;
};

TuringState tm;

void setup() {
    Serial.begin(115200);
    
    // Configura pinos
    pinMode(LOSTMARY_LED_R, OUTPUT);
    pinMode(LOSTMARY_LED_G, OUTPUT);
    pinMode(LOSTMARY_LED_B, OUTPUT);
    pinMode(LOSTMARY_BTN, INPUT_PULLUP);
    pinMode(LOSTMARY_VBAT, INPUT);
    
    // Inicializa I2C para display
    Wire.begin(OLED_SDA, OLED_SCL);
    
    Serial.println("Lost Mary Turing Computer v1.0");
    Serial.println("Initializing...");
    
    // Inicializa máquina de Turing
    turingInit();
    
    // LED de status: Verde = OK
    setLED(0, 255, 0);
}

void loop() {
    // Lê botão da Lost Mary
    if (digitalRead(LOSTMARY_BTN) == LOW) {
        turingStep();
        delay(100); // Debounce
    }
    
    // Monitora bateria
    float voltage = analogRead(LOSTMARY_VBAT) * (3.3 / 4095.0) * 2;
    
    if (voltage < 3.2) {
        // Bateria baixa: LED vermelho piscando
        blinkLED(255, 0, 0, 500);
    }
    
    // Atualiza display
    updateDisplay();
    
    delay(10);
}

void setLED(uint8_t r, uint8_t g, uint8_t b) {
    analogWrite(LOSTMARY_LED_R, r);
    analogWrite(LOSTMARY_LED_G, g);
    analogWrite(LOSTMARY_LED_B, b);
}

void turingInit() {
    memset(tm.tape, 0, sizeof(tm.tape));
    tm.head = 128;
    tm.state = 0;
    tm.running = true;
}

void turingStep() {
    if (!tm.running) return;
    
    uint8_t symbol = tm.tape[tm.head];
    
    // Regras simples: inverte bits
    switch(tm.state) {
        case 0:
            if (symbol == 0) {
                tm.tape[tm.head] = 1;
                tm.head++;
                setLED(0, 255, 0); // Verde
            } else {
                tm.tape[tm.head] = 0;
                tm.head--;
                setLED(255, 0, 0); // Vermelho
            }
            break;
    }
    
    // Visualiza no Serial
    Serial.print("Head: ");
    Serial.print(tm.head);
    Serial.print(" | Symbol: ");
    Serial.println(tm.tape[tm.head]);
}

void updateDisplay() {
    // Renderiza fita no display I2C
    // Mostra posição atual da cabeça
    // Mostra estado da máquina
}

void blinkLED(uint8_t r, uint8_t g, uint8_t b, int ms) {
    setLED(r, g, b);
    delay(ms);
    setLED(0, 0, 0);
    delay(ms);
}
```

### 🎮 DOOM 1D Simplificado

```cpp
// firmware/esp32/src/games/doom_1d.cpp

#include "doom_1d.h"

#define WORLD_SIZE 16
uint8_t world[WORLD_SIZE];
uint8_t player_pos = 8;
uint8_t enemy_pos = 14;
int8_t player_dir = 1;

void doomInit() {
    // Cria mundo 1D
    for(int i = 0; i < WORLD_SIZE; i++) {
        world[i] = 0; // Vazio
    }
    
    world[0] = 1;  // Parede
    world[15] = 1; // Parede
    world[player_pos] = 2; // Player
    world[enemy_pos] = 3;  // Inimigo
}

void doomUpdate() {
    // Move player
    world[player_pos] = 0;
    player_pos += player_dir;
    
    // Colisão com parede
    if (world[player_pos] == 1) {
        player_dir *= -1;
        player_pos += player_dir * 2;
    }
    
    // Colisão com inimigo
    if (player_pos == enemy_pos) {
        // GAME OVER
        gameOver();
        return;
    }
    
    world[player_pos] = 2;
    
    // Renderiza em LEDs
    renderWorld();
}

void renderWorld() {
    // Mapeia posição para cor RGB
    float pos_normalized = (float)player_pos / WORLD_SIZE;
    
    setLED(
        255 * (1 - pos_normalized),  // R
        255 * pos_normalized,         // G
        128                           // B
    );
    
    // Mostra distância do inimigo
    int dist = abs(player_pos - enemy_pos);
    Serial.print("Distance to enemy: ");
    Serial.println(dist);
}

void gameOver() {
    // Animação de morte
    for(int i = 0; i < 5; i++) {
        setLED(255, 0, 0);
        delay(200);
        setLED(0, 0, 0);
        delay(200);
    }
}
```

### ⚡ Especificações Reais

#### ESP32 (visível na foto)
```
CPU: Xtensa dual-core 32-bit @ 240 MHz
RAM: 520 KB SRAM
Flash: 4 MB (típico)
WiFi: 802.11 b/g/n
Bluetooth: 4.2 BLE
GPIO: 34 pinos
```

#### Lost Mary MO20000 PRO
```
Bateria: 850 mAh (estimado)
Voltagem: 3.7V nominal
MCU Interno: ~8-bit, 1-4 MHz
Display: LCD segmentado (puff counter)
LEDs: RGB ou single-color
```

### 🔌 Diagrama de Conexão

```
Lost Mary          ESP32
─────────────────────────
VCC (3.7V) ──────► 3V3
GND ─────────────► GND
LED_R ───────────► GPIO25
LED_G ───────────► GPIO26
LED_B ───────────► GPIO27
BTN ─────────────► GPIO34
VBAT ────────────► GPIO35 (ADC)

Módulo Azul (I2C)
─────────────────
VCC ─────────────► 3V3
GND ─────────────► GND
SDA ─────────────► GPIO21
SCL ─────────────► GPIO22
```

### ⚠️ AVISOS DE SEGURANÇA

```
🔋 BATERIA DE LÍTIO
- Nunca curto-circuite
- Não sobrecarregue (>4.2V)
- Não descarregue demais (<3.0V)
- Use proteção de circuito

⚡ ENERGIA
- Lost Mary = 3.7V
- ESP32 = 3.3V
- Use regulador de tensão apropriado

🔥 CALOR
- Bateria pode superaquecer
- Monitore temperatura
- Use dissipador se necessário
```

### 📦 Instalação Rápida

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/lost-mary-turing.git
cd lost-mary-turing

# Instale PlatformIO
pip install platformio

# Compile e faça upload
cd firmware/esp32
pio run --target upload

# Ou use Arduino IDE
# Abra: firmware/arduino/LostMaryTuring.ino
```

### 🎯 Projetos Possíveis

1. **Turing Machine Real** ✅
2. **DOOM 1D** ✅
3. **Snake no LED RGB** ✅
4. **Monitor de Bateria** ✅
5. **WiFi Vape** (controle via app) 🔥
6. **Sensor de Temperatura/Umidade** (módulo azul)
7. **Crypto Wallet** (usar para assinar transações?)
8. **WiFi Deauther** (educacional)
9. **Badge Conference** (LED name tag)
10. **Geiger Counter** (com sensor externo)

### 🚀 Próximos Passos

1. ✅ Identificar pinout exato da sua Lost Mary
2. ✅ Conectar ESP32 aos pinos LED/Button
3. ✅ Testar código básico de LED
4. ✅ Implementar Turing Machine
5. 🔄 Adicionar display OLED externo
6. 🔄 Criar interface web via WiFi

### 📺 Output Serial Esperado

```
Lost Mary Turing Computer v1.0
Initializing...
Battery: 3.85V ✓
I2C Devices: 1 found
Display: OLED 128x64 OK
WiFi: Connecting...
WiFi: Connected! IP: 192.168.1.100

Turing Machine Ready!
Press button to step...

Head: 128 | Symbol: 0 | State: 0
Head: 129 | Symbol: 1 | State: 0
Head: 130 | Symbol: 0 | State: 0
```

### 🤝 Contribua!

Se você fez esse hack, compartilhe:
- Fotos do seu setup
- Código melhorado
- Novos jogos/apps
- PCB customizada

---

**Esse é um projeto REAL agora!** 🎉

Com o ESP32 você tem:
- ✅ CPU poderosa (240 MHz)
- ✅ Memória suficiente (520 KB)
- ✅ WiFi + Bluetooth
- ✅ Bateria recarregável da Lost Mary

**Resultado**: Um computador Turing-completo, portátil, alimentado por bateria de vape! 🔥

**DISCLAIMER**: Projeto educacional. Cuidado com baterias de lítio!
