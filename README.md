# Kaktus Dobíječka Bot

![Python](https://img.shields.io/badge/Python-3.11-e89b8f?style=flat-square&labelColor=130c0b) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Cron-e89b8f?style=flat-square&labelColor=130c0b)

Skript, který každých 30 minut kontroluje web `mujkaktus.cz` a při vyhlášení akce Dobíječka pošle upozornění s časem konání na Telegram. Běží automaticky přes GitHub Actions.

## Co to dělá

- Parsuje přímo HTML stránky `mujkaktus.cz` pomocí `BeautifulSoup4` (bez cizích API).
- Posílá notifikaci přes Telegram Bot API.
- Poslední odeslaný termín ukládá do `posledni_zprava.txt`, aby nechodily duplicitní zprávy.

## Konfigurace

V nastavení repozitáře (**Settings → Secrets and variables → Actions**) přidej:

| Secret | Popis |
| :--- | :--- |
| `BOT_TOKEN` | Token bota z `@BotFather` |
| `CHAT_ID` | ID cílového Telegram chatu |

## Lokální spuštění

```bash
git clone https://github.com/pida888/Kaktus-bot.git
cd Kaktus-bot
pip install -r requirements.txt
python kaktus_bot.py
```

## Struktura

```text
├── .github/workflows/kaktus.yml   # Cron spouštěč (každých 30 min)
├── kaktus_bot.py                  # Scraping a odesílání zpráv
├── posledni_zprava.txt            # Historie posledního termínu
└── requirements.txt
```
