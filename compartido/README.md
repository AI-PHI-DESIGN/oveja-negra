# Recuerdos compartidos

Cada persona aporta aquí, con un pull request desde su fork, sus recuerdos reales exportados en un archivo `<alias>.jsonl`. Solo contienen datos de mercado (token, señales, resultado y fechas); nada personal.

```bash
# aportar los tuyos (sustituye tu-alias)
python -m memtrader --db data/live/memtrader.db export-memories --out compartido/tu-alias.jsonl --alias tu-alias

# aprender de los de todos (los duplicados se saltan solos)
python -m memtrader --db data/live/memtrader.db import-memories compartido/*.jsonl
```

```bash
# validar antes de mandar el pull request
python -m memtrader --db :memory: validate-shared compartido/tu-alias.jsonl
```
