# Instrucciones rápidas v1.4

1. Ejecutar:

```bash
pip install -r requirements.txt
streamlit run app.py
```

2. Cargar:
- PC-HIDRO
- PC-DESCARGA
- Eje del cauce

3. Usar:
- Base DEM: `PC-HIDRO · método DEM COP30 probado`
- Margen: `40 km`
- Remuestreo automático: activado
- Validación estricta de borde DEM: activada
- Verificar estabilidad por remuestreo alternativo: activada

4. Si la app se detiene por borde DEM:
- aumente margen;
- aumente área máxima bbox;
- revise PC-HIDRO, PC-DESCARGA o eje.

5. Si la app se detiene por estabilidad de remuestreo:
- use DEM más fino o propio;
- aumente máximo de celdas si la plataforma lo soporta;
- reduzca área bbox;
- revise si el punto está en cauce correcto.
