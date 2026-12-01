# Informe de Pruebas de Performance
## API PokeAPI – Servicio "Evoluciones" (`evolution-chain`)

**Autor:** Lucely Rubi Mendoza Deza  
**Fecha de ejecución:** 30/11/2026 
**Herramienta:** Apache JMeter 5.6.3  
**Tipo de prueba:** Prueba de humo (smoke test)

---

## 1. Endpoint evaluado

```
GET https://pokeapi.co/api/v2/evolution-chain/{id}/
Header: Accept: application/json
```

## 2. Contenido

### 2.1 Archivo JMeter (`Pokemon_Evolution_Chain (1).jmx`)

| Componente | Función |
|---|---|
| User Defined Variables | Centraliza host, protocolo, ruta, timeouts y nombre del archivo de salida. |
| HTTP Request Defaults | Define dominio y timeouts (conexión 5 s, respuesta 10 s) para evitar peticiones colgadas. |
| HTTP Header Manager | Envía `Accept: application/json` y un `User-Agent` explícito. |
| Cookie Manager y Cache Manager | Se limpian en cada iteración para que cada petición sea independiente y no salga de caché. |
| CSV Data Set Config | Lee `data_ids_pokemon.csv` y asigna cada id a la variable `id_pokemon`, con reciclaje al llegar al final. |
| Sampler `01 Evoluciones` | Petición GET a `/api/v2/evolution-chain/${id_pokemon}/`. |
| JSON Extractor (pokemon base) | `$.chain.species.name` |
| JSON Extractor (evoluciones) | `$.chain.evolves_to..species.name`, que recoge todas las evoluciones, incluso las anidadas. |
| JSR223 PostProcessor (Groovy) | Escribe en `evoluciones_pokemon.txt` una línea nueva por cada id. |
| Response Assertion 1 | El código HTTP debe ser 200. |
| Response Assertion 2 | El cuerpo debe contener `evolution_details`; de lo contrario la petición se marca como error. |
| Listeners | View Results Tree, Aggregate Report y Summary Report. |

### 2.2 Data de prueba (`data_ids_pokemon.csv`)

Se usaron 25 identificadores de cadena de evolución: del 1 al 24 y el 67.

### 2.3 Escenario de ejecución

| Parámetro | Valor |
|---|---|
| Tipo | Prueba de humo |
| Duración | 5 minutos (10 s de subida + 290 s sostenidos) |
| Usuarios concurrentes | 3 |
| Control de carga | Throughput Shaping Timer a 0.2 TPS (una petición cada 5 s en total, unas 60 en la prueba) |

### 2.4 Criterios de aceptación

| Criterio | Umbral |
|---|---|
| Tiempo de respuesta, percentil 90 | ≤ 0.4 s (400 ms) |
| TPS | 0.2 |
| Porcentaje de error | ≤ 2.5 % |

---

## 3. Resumen de resultados

La prueba se ejecutó el 30/11/2026 entre las 21:54 y las 21:59 (5 minutos) con 3 usuarios concurrentes. Se enviaron **62 peticiones**, todas con código HTTP 200 y con la aserción de `evolution_details` superada.

| Métrica | Resultado |
|---|---|
| Total de peticiones | 62 |
| Peticiones exitosas / fallidas | 62 / 0 |
| Porcentaje de error | 0.00 % |
| Tiempo de respuesta promedio | 379.53 ms |
| Mediana | 296.50 ms |
| Mínimo / máximo | 211 ms / 1375 ms |
| Percentil 90 | **451.60 ms** |
| Percentil 95 | 1294.10 ms |
| Percentil 99 | 1375.00 ms |
| Throughput (TPS) | 0.21 (0.2085) |
| Usuarios concurrentes máximos | 3 |
| Códigos HTTP obtenidos | 200 (62) |
| Fallos de aserción (`evolution_details`) | 0 |
| APDEX (T = 500 ms, F = 1.5 s) | 0.960 |
| Líneas escritas en `evoluciones_pokemon.txt` | 62 (0 con ERROR) |

![Figura 1. Dashboard de JMeter: información de la prueba, APDEX y resumen de peticiones](imagenes/Apache%20JMeter%20Dashboard2.png)

*Figura 1. Información de la prueba, APDEX (0.960) y resumen de peticiones (100 % PASS).*

![Figura 2. Tabla Statistics del reporte HTML](imagenes/Apache%20JMeter%20Dashboard1.png)

*Figura 2. Tabla Statistics: 62 muestras, 0 % de error, percentil 90 de 451.60 ms y 0.21 transacciones por segundo.*

Evidencias: `resultados/prueba_humo.csv`, `resultados/reporte_html/index.html` y `resultados/evoluciones_pokemon.txt`.

---

## 4. Análisis de criterios de aceptación

| Criterio | Umbral | Valor obtenido | Veredicto |
|---|---|---|---|
| Percentil 90 | ≤ 400 ms | 451.60 ms | **No cumple** (+51.6 ms, 12.9 % sobre el umbral) |
| TPS | 0.2 (rango aceptado 0.18 – 0.22) | 0.21 (0.2085) | **Cumple** |
| Porcentaje de error | ≤ 2.5 % | 0.00 % | **Cumple** |
| Usuarios | 3 | 3 | **Cumple** |

**Veredicto global: No aprobado** (se cumplen 2 de los 3 criterios de aceptación medibles; falla el percentil 90).

**Reglas de evaluación aplicadas:**

- **Percentil 90:** el criterio se cumple si el 90 % de las peticiones responde en 400 ms o menos.
- **TPS:** el Throughput Shaping Timer fija 0.2 TPS como objetivo, por lo que el valor medido oscila alrededor de 0.2 por el arranque y el cierre de la ventana de medición. Se considera aceptable un valor dentro del 10 % del objetivo (0.18 – 0.22).
- **Error:** se contabiliza como error toda respuesta con código distinto de 200 o que no contenga `evolution_details`.

### 4.1 Tiempo de respuesta (percentil 90)

El percentil 90 fue de 451.60 ms frente al máximo de 400 ms, por lo que el criterio no se cumple. Sin embargo, la distribución muestra que la mayoría de las peticiones fue rápida: 57 de 62 (91.9 %) respondieron en 500 ms o menos y la mediana fue de 296.50 ms. El percentil sube bruscamente alrededor del 92 % porque 5 peticiones tardaron más de 1.2 s.

![Figura 3. Response Time Percentiles](imagenes/Apache%20JMeter%20Dashboard.png)

### 4.2 TPS

Se obtuvo 0.21 TPS (0.2085) frente al objetivo de 0.2. Con 3 usuarios, el ritmo se mantuvo cerca de 0.20 peticiones por segundo durante la ejecución; la última marca del gráfico es menor porque corresponde a un tramo parcial al cierre de la prueba.

### 4.3 Porcentaje de error

0 fallos sobre 62 peticiones (0.00 %), por debajo del límite de 2.5 %. Las 62 respuestas fueron HTTP 200 y contenían `evolution_details`.

---

## 5. Conclusiones fundamentadas

1. **Latencia: el criterio no se cumple.** El percentil 90 fue de 451.60 ms, superior al umbral de 400 ms por 51.6 ms (12.9 %). El resto de las métricas es favorable: mediana de 296.50 ms, promedio de 379.53 ms y APDEX de 0.960 (rango "excelente" de la escala habitual, con T = 500 ms).
2. **El incumplimiento se explica por 5 picos de conexión, no por el procesamiento del servicio.** 5 de las 62 peticiones (8.1 %) tardaron entre 1224 y 1375 ms. En esas cinco, el tiempo de conexión fue de entre 1147 y 1231 ms, es decir, entre el 89.5 % y el 94 % del tiempo total. En las 57 peticiones restantes el tiempo de conexión fue de 137 a 302 ms (mediana 192 ms), el tiempo de respuesta promedió 298 ms y el máximo fue de 460 ms. Sin los cinco picos, el percentil 90 quedaría en torno a 400 ms, en el borde del umbral.
3. **Cada petición abrió una conexión nueva.** En las 62 muestras el tiempo de conexión fue mayor que cero, lo que es el comportamiento por defecto de JMeter al reiniciar las conexiones en cada iteración. Esto hace que cada medición incluya el establecimiento de la conexión segura (unos 190 ms de mediana), lo que reduce el margen disponible para cumplir un umbral de 400 ms.
4. **Estabilidad: el criterio se cumple.** No hubo errores (0.00 %, límite 2.5 %): 62 respuestas HTTP 200 y la aserción de `evolution_details` superada en todas, por lo que el servicio respondió de forma consistente durante los 5 minutos.
5. **Throughput: el criterio se cumple.** Se alcanzó 0.21 TPS frente al objetivo de 0.2, dentro del rango aceptado (0.18 – 0.22), lo que confirma que el Throughput Shaping Timer controló la carga con 3 usuarios concurrentes.
6. **Funcionalidad de la data.** El archivo `evoluciones_pokemon.txt` contiene 62 líneas, una por cada petición, sin ninguna línea de error, y cubre los 25 ids de la data. Las cadenas con varias etapas se capturaron completas, por ejemplo `ID: 18 | Pokemon: oddish | Evoluciones: gloom, vileplume, bellossom`. El id 67 devolvió las 8 evoluciones de Eevee: `vaporeon, jolteon, flareon, espeon, umbreon, leafeon, glaceon, sylveon`. El orden de las líneas no es secuencial porque los 3 usuarios trabajan en paralelo.
7. **Alcance y limitaciones.** Es una sola ejecución de 62 muestras con carga muy baja (0.2 TPS). Con tan pocas muestras, bastan 6 o 7 peticiones lentas (alrededor del 10 %) para modificar el percentil 90, de modo que el resultado es sensible a picos puntuales de red. Además, el servicio es público y externo, por lo que la latencia depende también de la red desde donde se ejecuta. La prueba valida disponibilidad y funcionamiento básico, pero no permite concluir sobre capacidad ni comportamiento bajo estrés.
8. **Recomendación.** Repetir la prueba al menos 2 o 3 veces, en distintos momentos, para confirmar si los picos de conexión se repiten, y reportar el tiempo de conexión por separado del tiempo de respuesta del servidor (columna `Connect` del CSV).
9. **Conclusión final.** Con los criterios estrictos del ejercicio, la prueba de humo se declara **no aprobada** únicamente por el percentil 90 (451.60 ms frente a 400 ms). El endpoint fue estable, sin errores, cumplió el TPS objetivo y devolvió correctamente los datos de evolución en todas las peticiones.

---
