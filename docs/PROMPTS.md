# Prompts para Claude Code

Pégalos en orden en una sesión de Claude Code con tu repositorio abierto. Cada uno deja el sistema funcionando y con tests antes del siguiente.

## Prompt 1 · Construir el sistema

```text
Quiero que construyas un AI trader de criptomonedas con memoria vectorial: antes de decidir si compra un token, el agente recupera de una base de datos vectorial las operaciones pasadas más parecidas (narrativa, señales sociales, liquidez, holders, volumen, comportamiento del fundador/comunidad en X) y usa esos recuerdos como contexto para decidir, en lugar de cargar miles de ejemplos en el prompt.

Trabaja de forma autónoma: explora primero el repo, documenta las suposiciones y no me preguntes salvo que una decisión bloquee de verdad el avance. Construye por fases y deja cada fase funcionando con tests antes de pasar a la siguiente.

Corrección clave: la memoria debe guardar operaciones ganadoras Y perdedoras, con las señales que se veían ANTES de entrar y el resultado real después. El score de un candidato debe ponderar similitud × resultado histórico de los recuerdos, recortando outliers para que un x100 no domine la decisión.

Arquitectura:
1. Ingesta: adaptadores desacoplados de mercado (Dexscreener/Birdeye para Solana memecoins; interfaz preparada para un CEX) y de contexto social (X API). Sin claves en el código: variables de entorno y .env.example.
2. Memoria vectorial: SQLite + embeddings locales sin dependencias, detrás de interfaces Embedder y MemoryStore para cambiar a un modelo real y a pgvector/Qdrant.
3. Recuperación: k vecinos por similitud coseno con umbral mínimo. Sin recuerdos útiles → no operar.
4. Decisión: score determinista y explicable. Un LLM opcional solo redacta el razonamiento y nunca se salta las reglas de riesgo.
5. Ejecución: SOLO paper trading. Interfaz Executor con el paper executor como única implementación.
6. Registro: cada decisión con candidato, recuerdos usados, score, decisión y tamaño; las operaciones cerradas se convierten en nuevos recuerdos.

Reglas de riesgo en código: máximo 2% del bankroll por operación, kill-switch con −5% diario, sin recuerdos por encima del umbral → no opera, límites de exposición y de operaciones por día. Todo en un único fichero de configuración con valores seguros.

Backtesting sin lookahead (solo recuerdos cerrados antes de cada fecha), con fees + slippage, y métricas: nº de operaciones, win rate, PnL total y por operación, drawdown máximo, y comparación con no hacer nada.

Entregables: Python 3.11+ tipado, CLI (sembrar memoria, añadir operación, evaluar candidato, paper trading, métricas), tests, README en español y demo offline que muestre un PAPER_BUY, un WATCH/SKIP y el razonamiento. Mercado: Solana memecoins en papel, bankroll ficticio de 1.000 €. Si algo no se puede verificar, dilo y deja el adaptador con datos mock. No prometas rentabilidad.
```

## Prompt 2 · Datos reales y modo observación

```text
Conecta las APIs reales: Dexscreener para el mercado y RugCheck para holders, concentración (excluyendo el pool) y riesgos on-chain, ambas sin clave. Pídeme aprobar el acceso de red que haga falta. Añade los comandos scan (evalúa tokens reales y abre posiciones en papel) y review (las cierra con el precio real). Añade un modo observación: scan anota TODOS los candidatos y review los convierte en recuerdos reales con su resultado neto de costes, para que la memoria crezca desde cero sin sesgo. No anotes dos veces el mismo token.
```

## Prompt 3 · Reglas de trader

```text
Añade las prácticas de gestión de riesgo más extendidas entre traders de memecoins, como flags duros configurables: liquidez bloqueada ≥ 90%, sin mint/freeze authority, insiders ≤ 10 redes, mcap/liquidez ≤ 30x, no comprar si cae más de un 50% en 1 h, mínimo un 40% de compras en 1 h. Añade salidas con stop-loss −30%, take-profit +100% y 24 h máximo, evaluadas en cada review con marcas de precio. Añade esas señales al embedding. Sé honesto: no prometas que esto gane dinero, el sistema debe medirlo.
```

## Prompt 4 · Piloto automático

```text
Prepara una tarea programada cada 4 horas, en el entorno con acceso a Dexscreener y RugCheck, que haga: review, scan y metrics sobre data/live/memtrader.db; después commit y push solo de ese archivo. Nunca seed. Si una API falla, no inventes datos. Al final, un resumen en español. Avísame dentro de una semana para revisar si hay datos para ajustar.
```

## Prompt 4b · Compartir con el rebaño (opcional)

```text
Añade a la tarea programada, después del scan: 1) clona https://github.com/AI-PHI-DESIGN/oveja-negra (público) e importa sus archivos con import-memories compartido/*.jsonl; 2) exporta mis recuerdos con export-memories --alias "<mi alias>" a compartido/<mi-alias>.jsonl en mi fork de oveja-negra, valídalo con validate-shared, súbelo a una rama de mi fork y abre (o actualiza) un pull request a AI-PHI-DESIGN/oveja-negra con solo ese archivo. Si algo falla, no inventes datos y dímelo en el resumen.
```

## Prompt 5 · Ajustar con datos (tras 1 o 2 semanas)

```text
Analiza data/live/memtrader.db: cuántos recuerdos reales hay, su win rate y por qué salieron (stop-loss, take-profit, tiempo, desaparecido). Compara ganadores y perdedores en cada filtro y umbral de config.toml (LP lock, insiders, mcap/liq, caída 1 h, presión compradora, liquidez, holders, top10, SL/TP, min_similarity, k). Propón ajustes concretos con cifras y avisa del riesgo de sobreajuste. No cambies nada hasta que te lo confirme.
```
