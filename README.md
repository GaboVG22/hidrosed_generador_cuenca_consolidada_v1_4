# HidroSed · Generador de Cuenca Consolidada v1.4

Versión con control de **no pérdida en delimitación de cuenca**.

## Qué corrige

La v1.3 remuestreaba DEM grandes para evitar caídas por exceso de celdas. La v1.4 agrega controles para que ese remuestreo no haga perder superficie relevante:

1. **Remuestreo sin recorte de raster**  
   Antes, para agrupar píxeles, se podían eliminar algunas filas/columnas al borde. Ahora el DEM se rellena con NoData hasta completar bloques, por lo que no se pierde extensión espacial.

2. **Validación estricta de borde DEM**  
   Si la cuenca hidrológica o de descarga toca el borde del DEM, la app no consolida el resultado, porque puede estar cortado.

3. **Validación de orden hidráulico**  
   La cuenca de descarga debe ser mayor que la cuenca hidrológica.

4. **Validación de contención**  
   La cuenca hidrológica debe quedar dentro de la cuenca de descarga.

5. **Validación de estabilidad por remuestreo alternativo**  
   La app compara el área calculada con un segundo remuestreo. Si la diferencia supera el umbral configurado, detiene el resultado.

## Parámetros recomendados

- Base DEM: `PC-HIDRO · método DEM COP30 probado`
- Margen: `40 km`
- Área máxima bbox DEM: `50.000 km²`
- Remuestrear automáticamente DEM grande: activado
- Validación estricta de borde DEM: activada
- Verificar estabilidad de área con remuestreo alternativo: activada
- Diferencia máxima aceptable: `12%`
- Radio ajuste a drenaje: `300 m`
- Máximo desplazamiento permitido: `300 m`

## Ejecución

```bash
pip install -r requirements.txt
streamlit run app.py
```
