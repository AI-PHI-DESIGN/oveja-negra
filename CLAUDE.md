# Instrucciones para Claude en este repositorio

- Proyecto Oveja Negra: AI trader con memoria vectorial. **Solo paper trading**: nunca añadas ejecución con dinero real, claves privadas ni firma de transacciones.
- Python 3.11+ con solo la librería estándar. Ejecuta `python -m pytest -q` y `python -m memtrader demo` después de cada cambio.
- Las reglas de riesgo viven en el código (`memtrader/risk.py`, `memtrader/decision.py`) y en `config.toml`. Un LLM nunca decide ni se salta esas reglas.
- Nunca ejecutes `seed` sobre `data/live/memtrader.db`: esa memoria es solo de datos reales.
- Sin lookahead: un candidato en la fecha t solo ve recuerdos cerrados antes de t.
- No prometas rentabilidad. Documenta en español.
