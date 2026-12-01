# Destinos OEP 2026 · Ayudantes de Instituciones Penitenciarias

Herramienta para ordenar los centros penitenciarios del Anexo XI según tu situación:
distancia y tiempo real en coche hasta casa, sueldo neto, alquiler en la zona, coste de vida,
horario y un plan a 3 años hasta volver a casa por concurso.

**Web:** https://marteyo.github.io/destinos-oep2026/

[![Captura de la web: los tres primeros centros, el mapa con tu lista y los parámetros](docs/captura.png)](https://marteyo.github.io/destinos-oep2026/)

## Qué hace

### Ranking automático
- Ordena los 80 centros (67 centros penitenciarios y psiquiátricos y 13 CIS) con cuatro pesos
  ajustables: dinero que te queda al mes, cercanía a casa, condiciones (horario, pabellón,
  transporte) y lo pedida que suele estar la plaza en concurso.
- Eliges tu origen (varias ciudades predefinidas o coordenadas propias) y las provincias donde
  no necesitas alquilar. Fuera de ellas se suman alquiler, coste de vida y viajes a casa.
- **Plan a 3 años**: valora cada destino contando lo que tardarías en volver a casa por
  concurso. Puedes cambiar el horizonte y la permanencia mínima antes de concursar.
- Si los CIS no te interesan, puedes quitarlos con una casilla. Están incluidos por defecto.

### Datos
- Rutas en coche reales (OSRM) para los orígenes predefinidos; estimación (≈) para el resto.
- Alquileres de referencia por municipio (Idealista, Fotocasa), corregibles a mano en cada centro.
- Sueldo, horario y categoría de cada centro, con el desglose completo al pulsar una fila.

### Tu lista a mano
- **★** fija un centro arriba y **✕** lo manda al final.
- **Arrastra una fila** a otro puesto: ese centro y los que quedan por encima se fijan.
- **↑ ↓** en los centros fijados para moverlos puesto a puesto.
- **Fijar todo el orden** congela la lista completa para reordenarla a tu gusto.
- **Quitar fijados y descartes** vuelve al orden automático.

### Vista
- Selector de **columnas** encima de la tabla. La columna «Vida» va oculta por defecto;
  ocultarla no cambia el cálculo.
- Mapa de centros con tu posición en la lista y gráfico de tiempo a casa frente a dinero que te queda.

### Exportar
- **PDF con el formato del Anexo XI**, con tu orden final, incluidos los cambios a mano.
  Las 81 líneas: los 80 centros y Servicios Centrales (COD 69) al final.
- **Copiar como tabla** para pegarlo en Excel o en el formulario.

Todo se calcula en tu navegador. Las preferencias se guardan solo en tu equipo (localStorage).

## Aviso
No es una herramienta oficial ni está vinculada al Ministerio del Interior.
Los datos son estimaciones; comprueba siempre la convocatoria y las resoluciones oficiales
antes de entregar tu petición.
