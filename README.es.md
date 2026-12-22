# Ruta de Hitos · ARA 3801

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Ruta de Hitos logo">

**Planificador de adaptaciones de lectura de pantalla con etapas, costos estimados y prioridades.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planificador de adaptaciones de lectura de pantalla con etapas, costos estimados y prioridades. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Ordena las adaptaciones para que cada etapa desbloquee la siguiente para las personas afectadas.
- Los costos aquí son tus estimaciones: pide presupuestos reales antes de comprometer fondos.
- Las etapas prioritarias eliminan bloqueos completos, no son las más fáciles.
- Revisa el plan con quienes usan la adaptación, no solo sobre esas personas.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:38010> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Etapas de adaptación planificadas** = `20.0`
- **Semanas disponibles** = `4.0`
- **Costo estimado por etapa** = `50.0`
- **Etapas prioritarias primero** = `5.0`

Salidas:

- **Costo total estimado**: `1000.0`
- **Etapas por semana**: `5.0`
- **Parte prioritaria (%)**: `25.0`
- **Días del plan**: `28.0`

```console
$ ./bin/ara3801 demo
Landmark Route
{"agent": "ara3801", "name": "Landmark Route", "inputs": [20.0, 4.0, 50.0, 5.0], "result": [1000.0, 5.0, 25.0, 28.0]}
$ ./bin/ara3801 calculate 20.0 4.0 50.0 5.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3801","port":38010}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación y práctica, no auditoría profesional de accesibilidad ni consejo de salud: cada número lo escribes tú, la demo es determinista sin conexión y ninguna tecnología de apoyo, lector de pantalla, subtitulado o servicio de lengua de señas corre dentro de este agente. La accesibilidad real se verifica con personas con discapacidad usando su propia tecnología; los deberes legales (por ejemplo afirmaciones de conformidad WCAG o la ley local de accesibilidad) piden profesionales cualificados y fuentes oficiales.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, textos alternativos - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
