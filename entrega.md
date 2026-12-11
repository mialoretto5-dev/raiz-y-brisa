# Entrega: Raíz y Brisa

## Parte 1. Lo que estaba mal

Datos falsos o que no estaban en contexto.md:
- Decía "más de 5 años de experiencia"; la marca se fundó en 2024.
- Decía "productos certificados por COFEPRIS"; no tiene certificaciones.
- Decía "enviados en 24 horas"; la entrega real es de 3 a 5 días hábiles.
- El jabón de avena costaba $150; el precio real es $180.
- El teléfono tenía los dígitos al revés (0124); el real es 442 555 0142.
- Los testimonios de María G. y Ana P. eran inventados; todavía no hay testimonios.
- El pie de página decía 2019; la marca es de 2024.
- La franja decía "Envío gratis en todos los pedidos", y con los números reales no se puede sostener.

Google:
- El sitio tenía noindex, nofollow, que le pide a Google no mostrarlo.
- El título de la pestaña era "Home" y no había descripción.
- El canonical apunta a otro sitio (tiendaejemplo-copia.com).

Diseño y contenido:
- Encabezado rosa con letras cian, franja verde y fondo gris con textura, fuera de los colores de marca.
- Fuentes mezcladas, texto gris claro difícil de leer y la sección de testimonios desacomodada.
- Los botones "Clic aquí" y "Haz clic aquí" no llevaban a ningún lado.
- El texto de bienvenida es genérico, podría ser de cualquier tienda.
- Las imágenes tienen textos alternativos malos ("imagen", "foto1") o ninguno.
- Celular: pendiente de revisar.

### Los tres problemas que más le cuestan a Lucía
1. El noindex: Google no muestra el sitio y casi nadie lo encuentra, así que no entran clientes nuevos.
2. El envío gratis en todos los pedidos: con el jabón pierde dinero en cada venta y la crema no llega al margen de 30%.
3. Los datos falsos (COFEPRIS, 24 horas, testimonios inventados): una clienta que recibe el pedido en 4 días y no ve certificación se siente engañada, y prometer certificaciones que no existen es un riesgo legal.

## Parte 3. La decisión

Cuenta por producto con envío gratis (envío que paga el negocio: $95; comisión: 3.5% del precio + $3):

| Producto | Precio | Costo | Comisión | Ganancia | Margen |
|---|---|---|---|---|---|
| Jabón de avena | $180 | $85 | $9.30 | -$9.30 | -5.17% |
| Crema de caléndula | $320 | $140 | $14.20 | $70.80 | 22.13% |
| Set de regalo | $540 | $230 | $21.90 | $193.10 | 35.76% |

Recomendación: no ofrecer envío gratis en todos los pedidos. Con el jabón Lucía pierde $9.30 por venta y la crema queda en 22.13%, debajo del 30% que ella pide. Solo el set de regalo cumple (35.76%), así que el envío gratis se limita al set.

Qué cambié en el sitio: la franja "Envío gratis en todos los pedidos" ahora dice "Envío gratis en el set de regalo. Entregas en 3 a 5 días hábiles."## Parte 2. Método de trabajo

Durante el examen utilicé Claude como asistente en el chat para revisar el sitio y orientarme en las correcciones. No utilicé skills instaladas en un agente, por lo que describo los métodos que sí apliqué.

### Método 1. Comparación del sitio con contexto.md

- Qué hice: pedí ayuda para revisar el sitio y detectar información que no coincidía con los datos reales del negocio.
- Qué corregí: actualicé el teléfono, el año de fundación, el precio del jabón y los textos de tiempos de envío. También eliminé afirmaciones no comprobadas sobre certificaciones y testimonios.
- Un problema que no detecté inicialmente: la URL canónica (apunta a otro sitio) y los textos alternativos de las imágenes.

### Método 2. Búsqueda y reemplazo en el código

- Qué hice: abrí index.html en el Bloc de notas y cambié el código con buscar y reemplazar.
- Qué comprobé después: revisé los cambios con git status y git log, y confirmé que los commits se subieron a GitHub.

### Aprendizaje

No basta con corregir los textos visibles de una página. También hay que revisar los enlaces, los elementos técnicos y que todo lo publicado coincida con los datos reales del negocio.