# KAROL QUANT AI — Autonomous AI Quant Lab & Paper Trading Research Platform

Kompletny, modularny system badawczy paper trading i AI Quant Lab (Rozdziały 23–40):
- **12 portfeli głównych** + **100 niezależnych wariantów strategii AI Quant Lab** (10 rodzin × 10 wariantów po $6 000 = $600 000 kapitału symulacyjnego).
- **Współdzielony Market Data Engine** (REST Binance/CoinGecko z failoverem + WebSocket + automatyczne uzupełnianie luk).
- **System Ewolucji Strategii** (podział 20/30/30/20, 7 znormalizowanych metryk, Deflated Sharpe Ratio, pełna historia wersji).
- **AI Capital Protection** (warianty A–H równolegle, ratchet progu ochronnego w górę).
- **Counterfactual Engine**, **Early Opportunity Detector**, **Market Manipulation Detector**, **Global Market Intelligence**, **AI News & Political Impact**, **Crash Risk Engine**.
- **Inteligentna Alokacja Kapitału** (7 metod w tym HRP, Risk Parity, MinVar, Fractional Kelly; 0–100% gotówki; bramka kosztów).
- **12-Agentowy System Decyzyjny** z prawem weta Risk Managera (Agent 06), bez zależności od płatnych LLM.
- **Autonomiczny Audytor**, **Diagnostyka i Samonaprawa**, **Historyczna Pamięć Systemu** (`Decision ID` + k-NN), **System Oceny Gotowości LEVEL 0–5**, **Raport Dzienny (19:00 America/Chicago)** oraz **responsywny dashboard FastAPI**.

## Szybki start

```bash
pip install -r requirements.txt
python3 -m unittest karol_quant_ai/tests/test_end_to_end.py -v
```

### Uruchomienie dashboardu webowego (desktop + mobile)

```bash
uvicorn karol_quant_ai.web.dashboard:create_app --factory --host 0.0.0.0 --port 8000
```

Szczegółowy status modułów i znane ograniczenia znajdują się w pliku `REQUIREMENTS_MATRIX.md`.
