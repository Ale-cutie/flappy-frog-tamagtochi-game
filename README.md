# Flappy Frog

Mini animal de companie virtual de tip Tamagotchi,
dezvoltat în Python, folosind NiceGUI, HTML, CSS,
JavaScript și SVG.

## Funcționalități

- Hrănirea broscuței.
- Spălarea și îngrijirea acesteia.
- Gestionarea statisticilor și a stărilor emoționale.
- Widget interactiv pentru desktop.
- Urmărirea cursorului cu ochii.
- Conversații cu inteligență artificială prin Groq.
- Memorie persistentă a conversațiilor.
- Salvarea progresului jocului.
- Răspunsuri locale atunci când AI-ul nu este disponibil.

## Cerințe

- Python 3.10+
- pip
- Conexiune la internet pentru funcționalitățile AI.
- Cheie API Groq pentru conversațiile generate de AI.

## Instalare

```bash
pip install -r requirements.txt
```

## Configurarea inteligenței artificiale

Creează un fișier `.env` în directorul proiectului,
cu următorul conținut:

```env
GROQ_API_KEY=cheia_ta_api
GROQ_MODEL=openai/gpt-oss-20b
```

Opțional, pot fi configurate și modele de rezervă
prin variabila `GROQ_BACKUP_MODELS`.

Fișierul `.env` nu trebuie publicat pe GitHub,
deoarece conține cheia API.

În lipsa cheii API sau dacă serviciul AI nu este
disponibil, broscuța utilizează răspunsuri locale.

## Pornirea aplicației

```bash
python app.py
```

Deschide în browser:

http://localhost:8081

## Rutele aplicației

- `/` – jocul principal: hrănire, îngrijire,
  stări emoționale și statistici.
- `/widget` – broscuța interactivă, care urmărește
  cursorul și poate fi mângâiată.
- `/chat` – conversații cu broscuța, care răspunde
  în funcție de starea sa emoțională.

## Structura proiectului

- `app.py` – aplicația principală și logica jocului.
- `frog.py` – aspectul grafic al broscuței.
- `brain.py` – inteligența artificială și memoria.
- `widget.py` – widgetul pentru desktop.
- `pet.json` – salvarea stării broscuței.
- `requirements.txt` – dependențele proiectului.
- `.gitignore` – fișierele excluse din Git.
- `README.md` – documentația proiectului.