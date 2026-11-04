# Rider Manager

Aplicación web para armar el **rider técnico y plano de escenario** de una banda o agrupación sinfónica. Funciona en el navegador, en computador o celular, sin instalar nada.

Hecho por **Pandemia Producciones** para el Programa Departamental de Bandas de Caldas.

## Qué hace

- Dibuja el plano de escenario con el podio del director, filas en **arco**, filas **rectas** y filas de **percusión**.
- Cada fila puede ir al **centro**, a la **izquierda** o a la **derecha**.
- **Compartir nivel:** dos medias filas (una a la izquierda y otra a la derecha) pueden quedar a la misma distancia del director, por ejemplo Clarinetes 1 y Clarinetes 2 en el mismo arco.
- Calcula los totales de **sillas**, **atriles** y **puestos de percusión**, con el detalle por fila.
- El plano se ajusta solo: si hay muchas filas o muchas sillas, se acomoda para que todo quepa.
- **Guarda automáticamente** el trabajo en el navegador: si cierras o recargas la página, el plano sigue ahí.
- **Exporta a PDF** en una sola hoja tamaño carta.

## Cómo se usa

1. Escribe el nombre de la agrupación al lado de **RIDER**, en la parte de arriba.
2. En **Configurar fila**, escribe el nombre de la fila (por ejemplo: Clarinetes), elige el tipo de formación, la alineación y la cantidad de sillas y atriles.
3. Presiona **Insertar al plano**. Repite con cada fila, empezando por la más cercana al director.
   - Para poner dos secciones lado a lado en el mismo nivel: agrega la primera a la **Izquierda**; luego agrega la segunda a la **Derecha** y marca **"Compartir nivel con la fila anterior"**.
4. Para cambiar una fila usa **Editar**; para quitarla, **Eliminar**.
5. Cuando esté listo, presiona **Exportar Rider (PDF)** y, en la ventana que se abre, elige **"Guardar como PDF"** en *Destino*.
6. Para empezar otro rider, usa **Nuevo plano (borrar todo)**.

> El guardado automático queda solo en el navegador y el equipo donde se hizo. Si abres la app en otro celular o computador, el plano no aparecerá allí.

## Archivos

Toda la aplicación está en un solo archivo: `index.html`.
