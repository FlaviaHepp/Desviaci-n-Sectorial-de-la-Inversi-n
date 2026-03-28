# Desviación Sectorial de la Inversión

ADX Individual vs ADX Sectorial

Este proyecto implementa una consulta SQL que identifica acciones con una tendencia excepcionalmente fuerte dentro de sectores estructuralmente débiles o laterales.

La señal busca aislar fortaleza individual real, separándola del ruido sectorial.

## 🧠Idea central

Normalmente se asume que:
- si un sector es débil, sus acciones también lo son
- la tendencia viene “de arriba hacia abajo”

Este enfoque rompe esa lógica:
- Algunas acciones no siguen al sector: se defienden solas.

Cuando un activo muestra un ADX muy alto mientras su sector carece de tendencia, suele indicar:
- demanda idiosincrática
- flujo defensivo
- liderazgo silencioso

## 📊Valor de negocio

Identifica outliers positivos

Útil para:
- stock picking defensivo
- rotación intra-sectorial
- estrategias long selectivas en mercados laterales
- Reduce dependencia del ciclo sectorial

## 🗄️Estructura de datos esperada

- tickers
- campo	descripción
- ticker_id	Identificador del activo
- sector	Sector económico
- indicadores_tecnicos
- campo	descripción
- ticker_id	Identificador
- fecha	Fecha
- adx_14	ADX de 14 períodos

## ⚙️Lógica de la consulta

- Calcula el ADX promedio del sector
- Filtra sectores con tendencia débil o lateral (ADX < 20)

Dentro de esos sectores, identifica acciones con:
- ADX individual > 40
- Ordena por fortaleza individual descendente

## 🔎Interpretación de resultados

- ADX alto → tendencia fuerte y sostenida
- Sector sin tendencia → ausencia de viento de cola

Conclusión:
- la acción lidera por mérito propio
- suele actuar como refugio relativo

## 🚀Posibles extensiones

- Confirmar con RSI > 50
- Analizar persistencia del ADX alto
- Comparar performance vs ETF sectorial
- Detectar rotación temprana de capital

## 📝Notas finales

- Señal robusta en mercados inciertos
- No depende de momentum general
- Excelente complemento de análisis sectorial clásico

## 👤Autora
Flavia Hepp Proyecto de SQL aplicó un análisis de riesgo basado en eventos.

***
📊 A veces, la mejor oportunidad… está donde nadie está mirando.

---

¿Qué pasa cuando:

* 📉 Un sector entero está débil (sin tendencia)
* 📈 Pero una sola acción dentro de ese sector muestra una tendencia MUY fuerte

---

Eso fue lo que analicé:

👉 ADX individual vs ADX sectorial

Buscando casos donde:

* 🔴 ADX del sector < 20 → sin tendencia clara
* 🔵 ADX del activo > 40 → tendencia muy fuerte

---

💡 ¿Qué significa esto?

No es lo normal.

👉 Es una **desviación estructural**

Mientras el sector no ofrece oportunidades claras…

* Esa acción se mueve con fuerza
* Tiene dirección
* Atrae capital

---

🧠 Insight clave:

No todas las oportunidades están en sectores fuertes.

👉 A veces están en *outliers dentro de sectores débiles*

---

📈 ¿Qué puede haber detrás?

* Empresas defensivas
* Ventajas competitivas específicas
* Narrativas propias (no sectoriales)
* Flujo institucional selectivo

---

🚀 Aplicaciones:

* Stock picking más preciso
* Estrategias long/short (long outlier, short sector)
* Detección de líderes ocultos
* Features para modelos cuantitativos

---

🧠 Takeaway:

El mercado no se mueve en bloque.

👉 Siempre hay excepciones…
y ahí suele estar la oportunidad.

---

Estoy explorando insights combinando SQL + análisis cuantitativo para detectar este tipo de patrones.

Si te interesa este enfoque, conversemos 👇

#DataScience #Quant #Finance #Trading #MachineLearning #SQL #Investing

