
                         ENG:

```
ai_maniac_release/
├── gmod_addon/          ← Addon for Garry's Mod (Lua)
│ └── ai_maniac/
│       └── lua/
│ ├── autorun/server/sv_ai_maniac.lua server (management, hunting)
│ └── entities/npc_ai_maniac/
 init.lua — Maniac's server logic
 cl_init.lua — client effects (eyes, screen, horror)
-shared.lua - shared data
├── ai_backend/          ← Python backend (AI brain)
│   ├── config.py — SETTINGS (API keys, victim's name, person)
│ ├── server.py is the main server (GMod ↔ ChatGPT link)
│ ├── listener.py — Microphone tapping (Whisper)
│ ├── effects.py — Voice processing (horror effects)
│ └── requirements.txt — Python Dependencies
,── README.md " You're here
"`

### Step 1: Python Backend
1. Make sure that **Python 3.10+ is installed on your PC**
2. Open the command prompt (cmd) and go to the folder `ai_backend/`:
   ```
   cd path\to\ai_maniac_release\ai_backend
   ```
3. Install the dependencies:
``
   pip install -r requirements.txt
   ```

### Step 2: API Keys
Open the file **`config.py `** in any text editor and fill in:

1. **OpenAI API Key (REQUIRED):**
- Go to https://platform.openai.com → API Keys → Create
   - Insert the key instead of `sk-YOUR-API-KEY-HERE`
- ⚠️ You need an account balance (GPT-4o-mini costs pennies)

2. **ElevenLabs API Key (OPTIONAL, but cooler voice):**
- Log in to https://elevenlabs.io → Profile → API Key
- Insert the key and Voice ID
- If you don't fill it out, OpenAI TTS will be used (it also works!)

3. **Victim's name:**
- Replace `VICTIM_NAME`, `VICTIM_REAL_NAME` and the rest of the fields with your own data
   - It's necessary for the maniac to address you by your first name.

4. **The path to GMod:**
- If Steam is not installed in the standard path, change the `GMOD_PATH`

### Step 4: Launch
1. ** First** launch the backend:
``
   python server.py
   ```
   You'll see:
   ```
   🔪 AI MANIAC BACKEND v3 (FILE-BASED)
   🧠 Model: gpt-4o-mini | 🎙️ Voice: onyx
   🎤 Microphone: ON
   ✅ All systems running. Waiting for GMod...
   ```

2. **Then** launch Garry's Mod and download any map (I recommend dark maps: `gm_construct_13_beta`, `rp_downtown`, `gm_flatgrass_night')

3. **IMPORTANT:** There must be a navigation mesh on the map! 
   If it is not there, write in the GMod console (`~`):
   ```
   nav_generate
   ```
   Wait until it is generated, then restart the card.
                                                    
                           RUS:

```
ai_maniac_release/
├── gmod_addon/          ← Аддон для Garry's Mod (Lua)
│   └── ai_maniac/
│       └── lua/
│           ├── autorun/server/sv_ai_maniac.lua   — сервер (управление, охота)
│           └── entities/npc_ai_maniac/
│               ├── init.lua       — серверная логика маньяка
│               ├── cl_init.lua    — клиентские эффекты (глаза, экран, хоррор)
│               └── shared.lua     — общие данные
├── ai_backend/          ← Бэкенд на Python (мозг ИИ)
│   ├── config.py        — НАСТРОЙКИ (API ключи, имя жертвы, персона)
│   ├── server.py        — Основной сервер (связь GMod ↔ ChatGPT)
│   ├── listener.py      — Прослушка микрофона (Whisper)
│   ├── effects.py       — Обработка голоса (хоррор-эффекты)
│   └── requirements.txt — Зависимости Python
└── README.md            ← Ты здесь
```

---

### Шаг 1: Python Backend
1. Убедись, что на ПК установлен **Python 3.10+**
2. Открой командную строку (cmd) и перейди в папку `ai_backend/`:
   ```
   cd путь\к\ai_maniac_release\ai_backend
   ```
3. Установи зависимости:
   ```
   pip install -r requirements.txt
   ```

### Шаг 2: API Ключи ⚠️
Открой файл **`config.py`** в любом текстовом редакторе и заполни:

1. **OpenAI API Key (ОБЯЗАТЕЛЬНО):**
   - Зайди на https://platform.openai.com → API Keys → Create
   - Вставь ключ вместо `sk-YOUR-API-KEY-HERE`
   - ⚠️ Нужен баланс на аккаунте (GPT-4o-mini стоит копейки)

2. **ElevenLabs API Key (ОПЦИОНАЛЬНО, но круче голос):**
   - Зайди на https://elevenlabs.io → Профиль → API Key
   - Вставь ключ и Voice ID
   - Если не заполнишь — будет использоваться OpenAI TTS (тоже работает!)

3. **Имя жертвы:**
   - Замени `VICTIM_NAME`, `VICTIM_REAL_NAME` и остальные поля на свои данные
   - Это нужно, чтобы маньяк обращался к тебе по имени

4. **Путь к GMod:**
   - Если Steam установлен не в стандартный путь, поменяй `GMOD_PATH`

### Шаг 4: Запуск
1. **Сначала** запусти бэкенд:
   ```
   python server.py
   ```
   Ты увидишь:
   ```
   🔪 AI MANIAC BACKEND v3 (FILE-BASED)
   🧠 Model: gpt-4o-mini | 🎙️ Voice: onyx
   🎤 Microphone: ON
   ✅ All systems running. Waiting for GMod...
   ```

2. **Потом** запусти Garry's Mod и загрузи любую карту (рекомендую тёмные карты: `gm_construct_13_beta`, `rp_downtown`, `gm_flatgrass_night`)

3. **ВАЖНО:** На карте должен быть навигационный меш! 
   Если его нет — в консоли GMod (`~`) напиши:
   ```
   nav_generate
   ```
   Подожди пока сгенерируется, потом перезагрузи карту.
