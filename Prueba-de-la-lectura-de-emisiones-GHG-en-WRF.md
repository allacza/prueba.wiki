A continuación se presentan los pasos para la inclusión en emisiones GHG en modelizaciones de largo plazo con el modelo WRF.

1. Determinación del dominio de modelización:
Se ha generado el área de modelización sobre Sudamérica a 25x25 km, mediante QGIS.

![Area_sudamerica](https://github.com/user-attachments/assets/4ace1a4b-016b-4eb6-a9e8-262476c53213)

2. Preprocesamiento:

* Se leen datos de las condiciones atmosféricas y la temperatura de agua de mar del modelo NorESM2-MM, que esta a una resolución espacial de 1.25° en longitud y 0.9424084° en latitud, para marzo del 2031.
* Luego de modificar los dominios y periodo a modelizar en el archivo "**namelist.wps**"
* Se ejecuta **./geogrid.exe** , para generar las condiciones de borde geográficas.
* Se genera el enlace a los datos atmosféricos: ./link_grib.csh atm_203103_NorESM2-MM.grb .
* Unir mediante ./metgrid.exe

3. Modelización:
