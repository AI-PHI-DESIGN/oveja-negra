# Cómo trabajamos en Oveja Negra

1. **Solo paper trading.** Nadie añade ejecución con dinero real, claves privadas ni firma de transacciones.
2. **Tu memoria vive en tu copia privada**, creada con *Use this template*. Aquí solo va tu archivo `compartido/<tu-alias>.jsonl`.
3. **Todo entra por pull request desde tu fork**: tu archivo de `compartido/`, tu fila en `MIEMBROS.md` o cambios de código. Nunca toques los archivos de otros. La comprobación automática valida tus datos y pasa los tests; un mantenedor revisa y aprueba.
4. **Cambios de código o de `config.toml`:** rama propia y pull request, con `python -m pytest -q` en verde y explicando qué mejora. Se revisan antes de fusionar.
5. **Nunca subas claves** ni tu `.env`. Las claves van en los secretos de tu entorno de Claude Code.
6. **Nunca ejecutes `seed`** sobre una memoria real.
7. **Revisión semanal juntos** con el prompt 5 de `docs/PROMPTS.md`. Los umbrales se cambian solo con datos y por pull request.
