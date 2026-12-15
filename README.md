<p align="center"><img src="assets/oveja-negra.svg" width="170" alt="Logo Oveja Negra: una oveja negra sobre fondo ámbar"></p>

<h1 align="center">Oveja Negra</h1>
<p align="center"><b>Un AI trader de criptomonedas que recuerda antes de comprar.</b><br>Solo paper trading: aprende con datos reales sin arriesgar un euro.</p>

---

> **Aviso.** Esto es un experimento educativo. **No usa dinero real**: no tiene claves privadas, no firma transacciones y no envía nada a ninguna red. La mayoría de quienes operan con memecoins pierden dinero. Nada de esto es asesoramiento financiero.

## 🐑 Únete en 1 paso

1. Pulsa **Fork** arriba a la derecha y luego **Create fork**.
2. Abre https://claude.ai/code, elige tu fork y pega **este único mensaje** (cambia `MI-ALIAS` por el tuyo, en minúsculas y con guiones):

```
Quiero unirme a Oveja Negra con el alias MI-ALIAS. Hazlo todo tú, siguiendo docs/GUIA.md y docs/PROMPTS.md:
1) Comprueba que los tests pasan.
2) Crea compartido/MI-ALIAS.jsonl vacío y añade mi fila en compartido/MIEMBROS.md.
3) Abre un pull request a AI-PHI-DESIGN/oveja-negra con solo esos dos archivos.
4) Programa una tarea cada 4 horas que haga review y scan --source todas en papel, exporte mis recuerdos a compartido/MI-ALIAS.jsonl,
   importe los de compartido/*.jsonl y guarde la base de datos en mi fork. Nunca dinero real ni claves privadas.
5) Explícame en dos líneas qué has hecho.
```

Y ya está: el dueño aprueba tu pull request y entras en el rebaño. Tus recuerdos se guardan solos en tu fork; para compartir los nuevos, dile a Claude «abre un pull request con mis recuerdos».

## Qué hace

Antes de cada compra (en papel), el agente busca en su **memoria vectorial** las operaciones pasadas más parecidas y mira qué pasó con ellas. Compara narrativa, liquidez, holders, volumen, flujo de compras y ventas, y riesgos on-chain.

- **Guarda ganadoras y perdedoras**, con las señales de *antes* de entrar y el resultado real *después*. Así evita el sesgo de supervivencia.
- **Score = media del resultado de los vecinos, ponderada por similitud**, con los resultados recortados a [−100%, +200%] para que un x100 no domine.
- **Sin recuerdos parecidos, no opera.**
- **Reglas de riesgo en código**: 2% por operación, kill-switch con −5% en el día, límites de posiciones y de operaciones diarias.
- **Filtros contra trampas**: liquidez sin bloquear, mint/freeze authority, insiders, caídas bruscas y presión vendedora.
- **Salidas con reglas**: stop-loss −30%, take-profit +100%, máximo 24 h.
- **Aprende solo** con el *modo observación*: anota todos los tokens que ve y, horas después, guarda lo que pasó con ellos.

```
Dexscreener → RugCheck → Memoria → Decisión → Riesgo → Papel → Registro ─┐
     ▲                                                                   │
     └──────────────────── nuevo recuerdo ◄──────────────────────────────┘
```

## Empezar en 2 minutos (sin cuentas ni claves)

Requisito: Python 3.11 o superior. No hay dependencias externas.

```bash
git clone <url-de-este-repositorio> oveja-negra
cd oveja-negra
python -m memtrader demo        # demo offline con datos de ejemplo
python -m pip install pytest && python -m pytest -q   # tests
```

## Con datos reales (en papel)

```bash
python -m memtrader --db data/live/memtrader.db scan     # evalúa los últimos tokens de Solana
python -m memtrader --db data/live/memtrader.db review   # aplica stop-loss/take-profit/tiempo con el precio real
python -m memtrader --db data/live/memtrader.db metrics  # resultados
```

### Aprender juntos

```bash
python -m memtrader --db data/live/memtrader.db export-memories --out compartido/tu-alias.jsonl --alias tu-alias
python -m memtrader --db data/live/memtrader.db import-memories compartido/*.jsonl
```

Solo comparte datos de mercado, nunca datos personales. Para aportar: *fork* → tu archivo en `compartido/` → *pull request*. Detalles en [docs/GUIA.md](docs/GUIA.md#8-compartir-recuerdos-con-tus-amigos).

Ejecuta `scan` y `review` cada pocas horas (por ejemplo, con cron o con una tarea programada de Claude Code). **No ejecutes `seed`** en esa base de datos: la memoria debe tener solo datos reales.

## Documentación

| Documento | Qué tiene |
|---|---|
| [docs/GUIA.md](docs/GUIA.md) | Paso a paso: cuentas, montarlo con Claude Code y ponerlo en automático |
| [docs/PROMPTS.md](docs/PROMPTS.md) | Los prompts exactos para reconstruirlo o ampliarlo con Claude |
| [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md) | Módulos, flujo de decisión, backtest sin lookahead, riesgos y siguientes pasos |
| [docs/DINERO-REAL.md](docs/DINERO-REAL.md) | Criterios y pasos para dar el salto a dinero real (fase 2), cuando toque |
| [config.toml](config.toml) | Toda la configuración (riesgo, filtros, salidas, costes) |

## Webs que usa

| Servicio | Para qué | ¿Cuenta? |
|---|---|---|
| [Dexscreener](https://dexscreener.com) | precio, liquidez, volumen, flujo de órdenes | no |
| [RugCheck](https://rugcheck.xyz) | holders, insiders, liquidez bloqueada, authorities | no |
| [Birdeye](https://bds.birdeye.so) | holders (alternativa) | opcional, gratis |
| [X API](https://developer.x.com) | menciones y sentimiento | opcional, de pago |
| [Anthropic API](https://console.anthropic.com) | redactar el razonamiento (no decide) | opcional |

Las claves opcionales van en variables de entorno (ver `.env.example`), **nunca en el código**.

## Créditos

Proyecto **Oveja Negra**, de Alvaro Vila Gil. Construido con [Claude Code](https://claude.com/claude-code). Licencia MIT (ver [LICENSE](LICENSE)).
