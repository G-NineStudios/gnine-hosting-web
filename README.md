# G-Nine Hosting

Página web informativa de **G-Nine Hosting**, un servicio de alojamiento de servidores de Minecraft dedicados con trato cercano y precios ajustados.

> **Estado:** primera versión, solo informativa. Los servidores todavía no están disponibles y no hay zona de contacto. La web muestra los planes y precios previstos.

## Qué incluye la web

- **Presentación del servicio** y de lo que se ofrece en todos los planes: panel Pterodactyl, subdominio gratis, entrega lista para jugar, atención directa y sin permanencia.
- **Ofertas de bienvenida**: primer mes con descuento, prepago de 3 meses (con +10 GB de disco y +1 slot de backup de regalo) y prueba gratuita de 3 días.
- **Planes detallados** en dos gamas, con precio del primer mes, precio mensual y prepago de 3 meses:
  - **Standard** (Intel i5-4460 + HDD): Stone, Iron, Gold y Standard Full.
  - **Pro / Modded** (Intel i7-9700K + SSD): Emerald, Diamond, Netherite y Pro Dedicated.
- **Calculadora de planes** con deslizadores de jugadores y presupuesto, que recomienda el plan más ajustado.
- **Extras opcionales**: almacenamiento, slots de backup y configuración avanzada a medida.
- Diseño **responsive** con modo claro y oscuro automático.

## Tecnología

Sitio estático de un solo archivo, sin dependencias ni proceso de compilación:

- HTML, CSS y JavaScript sin frameworks.
- Tipografías de Google Fonts (Outfit y Press Start 2P), con fuentes del sistema como alternativa.

## Estructura

```
.
├── index.html   # La web completa (HTML + CSS + JS)
└── README.md
```

> Si descargas la web con otro nombre (por ejemplo `g-nine-hosting.html`), renómbrala a `index.html` para que GitHub Pages y otros servicios la sirvan como página principal.

## Ejecutarla en local

Basta con abrir `index.html` en el navegador. Si prefieres un servidor local:

```bash
python3 -m http.server 8000
# y abre http://localhost:8000
```

## Publicarla

Al ser un sitio estático, funciona en cualquier alojamiento estático. Con **GitHub Pages**:

1. Sube `index.html` a la rama principal del repositorio.
2. En *Settings → Pages*, elige la rama y la carpeta raíz (`/`).
3. Guarda y espera a que se genere la URL.

## Personalización

Todo está en `index.html`.

### Colores

Los colores son variables CSS al principio del bloque `<style>`. Hay un conjunto para el modo claro (`:root`) y otro para el oscuro. Las más útiles:

| Variable | Uso |
|---|---|
| `--ac`, `--ac2` | Color principal (morado) y su variante |
| `--pro`, `--pro2` | Color de la gama Pro / Modded (turquesa) |
| `--bg`, `--bg2`, `--card` | Fondos y tarjetas |

### Planes y precios

Los planes están en el array `P` del bloque `<script>`. Cada fila sigue este orden:

```js
[gama, nombre, RAM_GB, tipo_RAM, CPU, disco_GB, tipo_disco, backups, MySQL,
 "ideal para", precio_mensual, prepago_3_meses, es_nodo_entero, primer_mes]
```

Las gamas (`G`) y los tipos de servidor de la calculadora (`T`) están justo debajo.

### Calculadora

La recomendación se calcula así:

1. Cada tipo de servidor define una **RAM base** y si necesita SSD.
2. Los **jugadores** suman RAM extra: 0 GB hasta 8, +2 GB hasta 15, +3 GB hasta 25 y +4 GB a partir de ahí.
3. Se filtran los planes con RAM suficiente y, según las opciones marcadas, solo SSD y/o solo nodo entero.
4. Se elige el **más barato que cumpla**, respetando el presupuesto si es posible (el valor máximo del deslizador equivale a «sin límite»).

Estos umbrales son orientativos y pueden ajustarse en la función `calc()`.

### Cuando abra el servicio

Para pasar de web informativa a web de contratación habrá que:

- Quitar las etiquetas y avisos de «Próximamente» (menú, cabecera, gamas, aviso del inicio y pie).
- Sustituir la sección «Abrimos pronto» por una sección de contacto (por ejemplo, un enlace a Discord).

## Licencia

Pendiente de definir.
