# Versiones de Vertex Cut Studio

## 1.22.0 · 2 de enero de 2027

- **Cambiar de tamaño con el ratón**: las esquinas conservan la proporción; los puntos del centro cambian sólo el ancho o sólo el alto. Con Mayús se hace lo contrario.
- **Flechas en las medidas**: ancho, alto, lugar en la hoja y giro. Se elige cuánto cambia cada flecha (0.1, 0.5 o 1 cm) y se pueden dejar presionadas. Los demás campos de número también tienen flechitas.
- Un círculo estirado de un lado pasa a ser óvalo, y su línea de corte también.
- Un diseño girado crece hacia el lado que se arrastra, sin moverse del lado contrario.
- La imagen de relleno conserva su lugar cuando la forma cambia de tamaño.

![Un círculo estirado a óvalo, con su línea de corte y las flechas de medidas](imagenes/medidas.png)

## 1.21.0 · 28 de diciembre de 2026

- **Respaldo completo en un clic** (Ayuda › Respaldo completo): proyectos, materiales, clientes, plantillas y calibración en un solo archivo. Sirve para cambiar de computadora. Antes de recuperar uno, se guarda lo que tiene.
- **Corte en una sola pieza** (pestaña Contornos): una sola línea de corte alrededor de todo el dibujo. Une las piezas separadas y se puede regresar a cortar cada una.
- **Abre archivos de Silhouette Studio (.studio3)** a su tamaño real y con sus líneas de corte. No trae fotos ni textos sin convertir a curvas.
- **Existencias de material**: anote cuántas hojas o metros le quedan; se descuentan al imprimir y avisa cuando queda poco.
- **¿Salió bien el corte?** Después de mandar una hoja a la máquina, la app pregunta y la marca como cortada.
- **Aviso de versión nueva** y «Buscar versión nueva» en el menú Ayuda.
- **Reporte para soporte** (Ayuda): un archivo con lo necesario para revisar un problema, sin su licencia ni su lista de clientes.
- Al deshacer hasta lo ya guardado o exportado se quitan «Cambios sin guardar» y «Archivos sin actualizar».

![Corte en una sola pieza](imagenes/una-pieza.png)

![Respaldo completo](imagenes/respaldo.png)

## 1.20.2 · 27 de diciembre de 2026

### Archivos SVG
- Se ven igual que en el archivo original: letras con sus huecos, colores, grupos y giros.
- El fondo blanco de la página se quita solo y las piezas entran agrupadas, con el corte en su orilla.
- Un dibujo más grande que la hoja entra reducido, y el programa avisa cuánto medía.
- Un grupo o varios diseños se agrandan y reducen juntos desde sus esquinas.

### Arreglado
- «Deshacer» regresa paso a paso lo que se movió, agrandó o giró con el ratón; ya no quita el diseño completo.
- Los diseños girados se miden como se ven: ya no se marcan como fuera del área segura si están bien.
- Las medidas de hojas y diseños respetan la unidad elegida, también al imprimir.
- La ventana de inicio se ve completa con nombres de proyecto largos.
