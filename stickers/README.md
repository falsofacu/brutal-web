# Stickers de la pared del hero

Los PNG de esta carpeta son **placeholders**. Reemplazalos por los tuyos con el mismo nombre:

| Archivo        | Cliente / trabajo        |
| -------------- | ------------------------ |
| `patotera.png` | Yipio · Patotera         |
| `ranga.png`    | Matu Venao · Ranga       |
| `katanga.png`  | Matu Venao · Katanga     |
| `delipop.png`  | Delipop                  |
| `blanes.png`   | B-LANES                  |

## Cómo tienen que ser

- PNG con **fondo transparente**, con el sticker ya hecho (troquel, borde, lo que quieras). La página no le agrega borde ni sombra: se ve exactamente como el PNG.
- Cualquier proporción. El ancho en la pared se define en `index.html` (`--w` en el `style` de cada `.stk`); el alto sale solo del PNG.
- Resolución recomendada: unos **400–600 px de ancho**. En la pared se ven chicos, pero al hacer hover crecen y el shader los dibuja a mayor resolución.

## Lo que sí hace la página encima del PNG

- **Arrugas de vinilo** (relieve iluminado). Si tu PNG ya trae arrugas, apagalas en ese sticker con `data-wrinkle="0"` en su `<a class="stk">`. Valores intermedios (`0.5`) las suavizan; `1` es el default.
- **Despegado** al hacer hover (la esquina más cercana al mouse se levanta y muestra el dorso) y más al mantener apretado el click.
- **Brillo** que sigue al mouse.

Todo eso sale del canal alfa del PNG, así que no hay que tocar nada más al reemplazarlos. Si el navegador no tiene WebGL, se muestra el PNG tal cual.

## Fotos del tooltip

`photos/<cliente>-1.webp` y `-2.webp`, unos 480 px. Se configuran en `data-imgs` de cada sticker.
