A continuación se presentan los pasos para la inclusión en emisiones GHG en modelizaciones de largo plazo con el modelo WRF.

1. Determinación del dominio de modelización:
Se ha generado el área de modelización sobre Sudamérica a 50x50 km, mediante QGIS.

![Area_sudamerica](https://github.com/user-attachments/assets/4ace1a4b-016b-4eb6-a9e8-262476c53213)

2. Preprocesamiento:

* Se leen datos de las condiciones atmosféricas y la temperatura de agua de mar del modelo **NorESM2-MM**, que esta a una resolución espacial de 1.25° en longitud y 0.9424084° en latitud, para marzo del 2031.

Luego de modificar los dominios y periodo a modelizar en el archivo "**namelist.wps**"
* Se ejecuta **./geogrid.exe** , para generar las condiciones de borde geográficas.
* Se genera el enlace a los datos atmosféricos: ./link_grib.csh atm_203103_NorESM2-MM.grb .
* Unir mediante ./metgrid.exe

3. Modelización:
* Preparar los archivos del WRF para la modelización.
* Generar las condiciones iniciales mediante el **./real.exe**
Errores revisar en el archivo: rsl.error.0000

* Generar el enlace de: CAMtr_volume_mixing_ratio.SSP585  a  CAMtr_volume_mixing_ratio (En la ultima versión de WRF el valor por defecto es SSP245)
#----------------------------------------------------------------------------------------------
 year[1] | co2 (ppmv) [2] | n2o (ppbv)[3] | ch4 (ppbv)[4] | cfc11 (ppbv)[5] | cfc12 (pppbv)[6]
 Non values are given by  -9999.999 values SSP585
   1765      277.913           274.372          738.986          0.000              0.000
   1766      277.958           274.392          739.831          0.000              0.000
   ...
   2031      455.779           341.521          2032.641        187.653            444.039

   2498      2011.010          406.617          1019.280          0.004             1.418
   2499      2010.360          406.609          1019.110          0.004             1.400
#----------------------------------------------------------------------------------------------
Y activa la opción (disponibles desde la versión WRF 4.4)
![image](https://github.com/user-attachments/assets/ca04f18d-52a3-41dc-805e-7ecfc4fd578a)


4. Postproceso:
Extraemos la precipitación con: cdo copy -apply,-expr,'pr=RAINC+RAINNC' [ wrfout_d01_2031-03-0* ] pr.nc

5. Análisis:

