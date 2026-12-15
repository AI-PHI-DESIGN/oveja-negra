## ¿Qué aportas?

- [ ] Mis recuerdos: `compartido/<mi-alias>.jsonl` (solo mi archivo)
- [ ] Me apunto en `compartido/MIEMBROS.md`
- [ ] Un cambio de código o de `config.toml` (explica abajo qué mejora y con qué datos)

## Comprobaciones

- [ ] `python -m memtrader --db :memory: validate-shared compartido/<mi-alias>.jsonl` dice «Todo correcto»
- [ ] `python -m pytest -q` en verde (si tocas código)
- [ ] No incluyo claves, `.env`, carteras ni datos personales
