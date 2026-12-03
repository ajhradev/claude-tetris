---
name: clima-local
description: Obtiene el clima actual y el pronóstico de la ubicación local del usuario (o de una ciudad indicada). Úsalo cuando pidan "clima", "temperatura", "pronóstico" o "va a llover".
argument-hint: "[ciudad opcional]"
allowed-tools: Bash(curl *)
---

# Clima local

Consulta el clima con wttr.in (sin API key). Sin argumento, wttr.in detecta la ubicación por IP.

## Pasos

1. Ciudad = `$ARGUMENTS` (vacía = ubicación automática por IP). Reemplaza espacios por `+`.
2. Ejecuta:

```bash
curl -s "https://wttr.in/<CIUDAD>?format=j1&lang=es"
```

3. Del JSON extrae:
   - `nearest_area[0]`: `areaName[0].value`, `country[0].value` (ubicación detectada)
   - `current_condition[0]`: `temp_C`, `FeelsLikeC`, `humidity`, `windspeedKmph`, `winddir16Point`, `precipMM`, `lang_es[0].value` (descripción)
   - `weather[0..2]`: `date`, `mintempC`, `maxtempC`, `hourly[*].chanceofrain` (máximo)

4. Responde en español, breve, con este formato:

```
📍 <ciudad, país>
Ahora: <temp>°C (sensación <feels>°C), <descripción>
Humedad <h>% · Viento <v> km/h <dir> · Lluvia <mm> mm
Próximos días:
- <fecha>: <min>–<max>°C, lluvia hasta <x>%
```

## Notas

- Si `curl` falla o no hay red, díselo al usuario; no inventes datos.
- La ubicación por IP puede ser aproximada; si parece errónea, sugiere pasar la ciudad: `/clima-local Lima`.
- Solo lectura: no modifica archivos del proyecto.
