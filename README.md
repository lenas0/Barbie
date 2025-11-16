# Habitación de Barbie 3D
## Descripción

Este proyecto recrea una habitación de ensueño estilo Barbie con gráficos 3D. Incluye una cama con dosel, ventana con cortinas, tocador con espejo y decoraciones en tonos rosa y fucsia. Los usuarios pueden rotar la cámara arrastrando el mouse y hacer zoom con la rueda para explorar cada detalle de la habitación.

## Características

- Cama con dosel y cortinas transparentes
- Ventana con marco blanco, cristal y cortinas decorativas
- Tocador completo con espejo y silla
- Alfombra circular blanca con detalles decorativos
- Paleta de colores rosa y fucsia con alto contraste
- Controles interactivos de cámara
- Iluminación ambiental con tonos rosados
- Sombras y efectos de profundidad
- Diseño responsive

## Tecnologías

- HTML5 - Estructura
- CSS3 - Estilos y diseño del panel de controles
- JavaScript (ES6) - Lógica de la escena 3D
- Three.js (r128) - Renderizado y gráficos 3D

## Instalación

Clona este repositorio y abre el archivo index.html en tu navegador web.

No requiere instalación de dependencias. Three.js se carga desde CDN.

## Estructura de archivos

El proyecto contiene:
- index.html - Estructura HTML principal
- main.js - Lógica de la escena 3D y controles
- style.css - Estilos visuales
- README.md - Este archivo

## Cómo usar

1. Abre index.html en tu navegador
2. Arrastra con el mouse para rotar la cámara alrededor de la habitación
3. Usa la rueda del mouse para acercar o alejar la vista
4. Explora todos los detalles de la habitación desde diferentes ángulos

## Elementos de la habitación

### Cama con dosel
- Base blanca con colchón
- Edredón rosa fucsia
- Almohadas rosa pastel
- Cuatro postes blancos
- Techo del dosel rosa intenso
- Cortinas transparentes en tres lados

### Ventana
- Marco blanco
- Cristal translúcido azul celeste
- Marco cruzado decorativo
- Cortinas rosa fucsia a los lados
- Cenefa superior rosa intenso
- Detalles decorativos blancos en la cenefa

### Tocador
- Mesa blanca con patas elegantes
- Cajones rosa fucsia
- Espejo grande con marco rosa intenso
- Reflejo celeste en el espejo
- Decoración dorada superior
- Ubicado junto a la ventana

### Silla del tocador
- Asiento circular rosa pastel
- Respaldo rosa fucsia
- Patas blancas

### Alfombra
- Base circular blanca
- Ocho círculos decorativos rosa fucsia
- Posicionada en el centro de la habitación

## Paleta de colores

- Fondo de escena: Rosa muy claro (#FFF0F5)
- Piso: Rosa medio (#FFB3D9)
- Paredes: Rosa claro (#FFC0E0)
- Cortinas: Rosa fucsia (#FF69B4)
- Elementos principales: Rosa intenso (#FF1493)
- Muebles base: Blanco (#FFFFFF)
- Almohadas y asiento: Rosa pastel (#FFB6D9)
- Cristal ventana: Azul celeste (#87CEEB)
- Espejo: Azul claro (#B0E0E6)
- Decoración especial: Dorado (#FFD700)
- Alfombra: Blanco con detalles fucsia

## Controles de cámara

### Rotación
Haz clic y arrastra con el mouse en cualquier dirección para rotar la cámara alrededor de la habitación. La cámara siempre mira hacia el centro de la escena.

### Zoom
Usa la rueda del mouse para acercar o alejar la vista. El zoom está limitado entre 6 y 20 unidades para mantener una buena perspectiva.

### Límites
La rotación vertical está limitada para evitar ángulos poco naturales y mantener una vista óptima de la habitación.

## Características técnicas

- Renderizado WebGL con antialiasing
- Sistema de sombras habilitado
- Iluminación combinada: ambiental, direccional y puntual
- Materiales con propiedades de metalness y roughness
- Transparencias en cristales y telas del dosel
- Geometrías optimizadas: esferas, cilindros, cajas y planos
- Sistema de grupos para organizar objetos complejos
- Animación a 60 FPS mediante requestAnimationFrame

## Geometrías utilizadas

- BoxGeometry para muebles, marcos y estructura
- SphereGeometry para decoraciones
- CylinderGeometry para postes, patas y asientos
- PlaneGeometry para paredes, suelo, cortinas y espejos
- CircleGeometry para alfombra y detalles decorativos

## Futuras mejoras

- Texturas realistas en muebles y telas
- Más decoraciones y accesorios
- Animaciones de cortinas moviéndose
- Efectos de partículas brillantes
- Música de fondo
- Modo día y noche
- Objetos interactivos al hacer clic
- Más habitaciones conectadas
- Sistema de personalización de colores
- Exportar vista como imagen

## Contribuciones

Las contribuciones son bienvenidas. Si deseas mejorar este proyecto:

1. Fork el repositorio
2. Crea una rama para tu feature
3. Commit tus cambios
4. Push a la rama
5. Abre un Pull Request


## Autor

Claudia Lorena Cerquera González
