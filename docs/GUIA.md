# Guía paso a paso: montar tu Oveja Negra

Hay dos caminos. Elige uno:

- **A. Usarlo tal cual**: clonas este repositorio y lo ejecutas. Solo necesitas Python.
- **B. Tu propia copia con Claude Code**, que además la mejora y la ejecuta en automático. Es el camino que se explica abajo.

## 1. Cuentas que necesitas

| Servicio | Dónde | ¿Obligatorio? |
|---|---|---|
| **GitHub**, para guardar el código y la memoria | https://github.com/signup | Sí, gratis |
| **Claude** con Claude Code | https://claude.ai (plan Pro o superior) | Sí para el camino B |
| Dexscreener y RugCheck | — | No hace falta cuenta |
| Birdeye (holders extra) | https://bds.birdeye.so | Opcional, gratis |
| X API (menciones) | https://developer.x.com | Opcional, de pago |

## 2. Copiar el proyecto a tu GitHub

1. Crea un repositorio **vacío y privado**. Con este enlace te sale ya rellenado: https://github.com/new?name=oveja-negra&visibility=private. No marques README, .gitignore ni licencia.
2. Si tienes acceso a este repositorio, también puedes pulsar **Use this template** o hacer un *fork*.

## 3. Conectar GitHub con Claude Code

1. Entra en https://claude.ai/code.
2. Conecta tu cuenta de GitHub (https://claude.ai/connect-github) e instala la app de Claude en tu repositorio.
3. Abre una sesión nueva y elige tu repositorio `oveja-negra`.

## 4. Construirlo o actualizarlo

- **Repositorio vacío**: pega el **prompt 1** de [PROMPTS.md](PROMPTS.md). Claude construye el sistema por fases, con tests y una demo.
- **Ya tienes este código**: pídele «ejecuta los tests y la demo» para comprobar que funciona.

## 5. Dar acceso a las APIs reales

Los entornos en la nube de Claude Code limitan a qué webs se puede conectar. Cuando Claude lo pida, **aprueba la tarjeta** para permitir:

- `api.dexscreener.com`
- `api.rugcheck.xyz`

Lo mejor es crear un entorno personal para este proyecto y no tocar el Default. Claude te lo propone solo; basta con aprobarlo. Las claves opcionales (Birdeye, X) se guardan como **secretos del entorno** en un formulario seguro. **Nunca las pegues en el chat.**

Después pega los **prompts 2 y 3**: datos reales, modo observación y reglas de trader.

## 6. Ponerlo en automático

Pega el **prompt 4**. Claude crea una tarea programada que, cada 4 horas:

1. revisa con el precio real lo que anotó antes (stop-loss / take-profit / 24 h) y lo guarda como recuerdo;
2. escanea los tokens nuevos de Solana y decide (PAPER_BUY / WATCH / SKIP);
3. guarda la base de datos en tu repositorio, porque el contenedor se borra entre sesiones;
4. te deja un resumen.

Puedes ver, pausar o borrar la tarea en https://claude.ai/code/routines.

## 7. Qué esperar

- **Primeros días: todo SKIP.** La memoria está vacía y sin recuerdos parecidos no se opera. Es lo correcto.
- **Después de 1 o 2 semanas** (cientos de recuerdos reales): pide el **prompt 5** para analizar qué filtros separan a ganadores de perdedores y ajustar `config.toml` con datos.
- **Nunca** pases a dinero real sin meses de paper trading con métricas honestas. Esta versión ni siquiera lo permite: `make_executor("live")` da error.

## 8. Compartir recuerdos con tus amigos

Cada uno empieza con la memoria vacía. Si juntáis los recuerdos, aprendéis todos más rápido: con 5 personas, en una semana tenéis lo que una sola tardaría cinco.

**Qué se comparte:** solo datos de mercado de cada token observado (dirección, señales, resultado real y fechas) y un alias opcional. **No** se comparten carteras, claves, nombres ni tu configuración.

**Cómo, con este repositorio público:**

1. Haz un **fork** de https://github.com/AI-PHI-DESIGN/oveja-negra (botón *Fork*, arriba a la derecha).
2. En tu fork, exporta tus recuerdos con tu alias y apúntate en `compartido/MIEMBROS.md`:
   ```bash
   python -m memtrader --db data/live/memtrader.db export-memories --out compartido/tu-alias.jsonl --alias "tu alias"
   python -m memtrader --db :memory: validate-shared compartido/tu-alias.jsonl   # debe decir «Todo correcto»
   ```
3. Haz commit de **solo esos dos archivos**, súbelos a tu fork y abre un **pull request** a `AI-PHI-DESIGN/oveja-negra`. Las siguientes veces, actualiza tu archivo y abre otro pull request (o actualiza el mismo).
4. Una comprobación automática valida tus datos y pasa los tests. Después, un mantenedor lo revisa y lo aprueba.
5. Para aprender de los de todos, descarga el repositorio original (es público, no necesitas permisos) e importa:
   ```bash
   git clone https://github.com/AI-PHI-DESIGN/oveja-negra /tmp/oveja-negra
   python -m memtrader --db data/live/memtrader.db import-memories /tmp/oveja-negra/compartido/*.jsonl
   ```

**Si mantienes el repositorio:** antes de aprobar un pull request con datos, mira que la comprobación esté en verde, que solo cambie el archivo de esa persona (y su fila en MIEMBROS.md) y que el alias no pise a otro.

**Reglas automáticas al importar:**
- Un token es un solo recuerdo: si ya lo tienes (porque lo observaste tú o te lo pasó otro), se salta.
- Nunca entran datos sintéticos de la demo.
- Las líneas con fechas imposibles o cifras raras se descartan y se cuentan.
- Los recuerdos conservan su fecha real de cierre, así que el backtest sigue sin mirar el futuro.

**Ojo:** si alguien comparte datos falsos, ensucia la memoria de todos. Comparte solo con gente de confianza, y si un archivo da muchos «inválidos», no lo uses. Con Claude Code puedes automatizarlo todo con el **prompt 4b**.

## Alternativa sin Claude: tu ordenador con cron

```bash
crontab -e
# cada 4 horas:
0 */4 * * * cd ~/oveja-negra && python -m memtrader --db data/live/memtrader.db review && python -m memtrader --db data/live/memtrader.db scan >> data/live/log.txt 2>&1
```
