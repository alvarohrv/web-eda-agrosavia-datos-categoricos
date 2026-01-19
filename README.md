# Visualizador web del EDA (datos categoricos)

Sitio web estatico para explorar los hallazgos del analisis exploratorio realizado sobre el dataset de Agrosavia para el municipio de Funza (Cundinamarca). Los notebooks y el flujo de codigo fuente del EDA estan en el repositorio principal: [analisis-exploratorio-agrosavia-datos-categoricos](https://github.com/alvarohrv/analisis-exploratorio-agrosavia-datos-categoricos).

## Contenido
- Vista previa del dataset crudo y descripcion del contexto.
- Tipos de variables (mayoritariamente categoricas) y cardinalidades tras normalizacion.
- Distribuciones PMF para cultivo, riego, drenaje y topografia (tablas + graficos estaticos).
- Tablas de contingencia para relaciones categoricas (por ejemplo, P(Riego | Cultivo)).
- Conclusiones sobre sistemas de riego y consideraciones agronomicas.
- Referencias visuales del territorio (Funza) y metadatos del dataset.

## Como consultarlo via web
El sitio web esta alojado en GitHub Pages y es accesible en:
[https://eda-agrosavia.agrupalatam.com/](https://eda-agrosavia.agrupalatam.com/)

## Como ejecutarlo localmente
1) Clona o descarga este repositorio.
2) Abre `index.html` directamente en tu navegador o usa una extension como Live Server para recarga rapida.
3) No se requieren dependencias ni servidores adicionales; es un sitio estatico puro.

## Datos y creditos
- Fuente de datos: AGROSAVIA "Vista Agrosavia Municipio Funza" en datos.gov.co.
- Autor: Alvaro Ruiz (estudiante ADSO - SENA).
- Fecha de revision del dataset: enero de 2026.
