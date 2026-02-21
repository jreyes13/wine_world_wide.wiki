# 📚 Clasificación y Fuentes Oficiales

Para asegurar la máxima precisión técnica en este proyecto, utilizamos como base la información oficial del **Ministerio de Agricultura, Pesca y Alimentación (MAPA)** del Gobierno de España.

## 🔗 Fuentes de Referencia
* **Portal de Calidad Diferenciada:** [DOP e IGP de España](https://www.mapa.gob.es/es/alimentacion/temas/calidad-diferenciada/dop-igp)
* **Documento Maestro de Vinos:** [Listado de Denominaciones de Origen Protegidas (PDF)](https://www.mapa.gob.es/es/dam/jcr:f9643333-ef75-4a2f-8864-afd1ade63fd1/02_vinos.pdf)

## 🏆 Jerarquía de Calidad (Pirámide del Vino)
El proyecto `wine_world_wide` organiza las consultas SQL siguiendo la pirámide de calidad definida en la normativa española. Es fundamental distinguir estas categorías al mapear, ya que cada una tiene requisitos geográficos distintos:

### 1. DOCa - Denominación de Origen Calificada
Es el nivel más alto. Reservado a vinos que han mantenido un altísimo nivel de calidad durante un largo periodo. 
* *Ejemplos:* Rioja y Priorat.

### 2. DO - Denominación de Origen
Vinos cuya calidad y características se deben exclusivamente al medio geográfico y a la mano del hombre. Es el grueso del proyecto.
* *Ejemplos:* Ribera del Duero, Rías Baixas, Navarra.

### 3. VC - Vinos de Calidad con Indicación Geográfica
Vinos producidos en una región determinada con aspiración a convertirse en DO. Son zonas con una delimitación geográfica muy clara pero a menudo más joven en el registro.
* *Ejemplos:* Cebreros, Sierra de la Salamanca.

### 4. VP - Vinos de Pago
La categoría máxima para una bodega individual. No cubren municipios enteros, sino fincas específicas con características de suelo y clima únicas ("pagos").
* *Nota para GIS:* En estos casos, la selección suele ser de parcelas catastrales específicas en lugar de términos municipales completos.

---
> **Objetivo del proyecto:** Traducir las zonas de producción descritas en estos documentos oficiales del MAPA a archivos geoespaciales y consultas SQL compatibles con QGIS.