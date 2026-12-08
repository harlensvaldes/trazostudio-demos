# El ciclo de vida de una mariposa
## Informe de producción y verificación

**Entregable:** MP4 de **45 s**, **1920 × 1080 (16:9)**, H.264 / yuv420p, **24 fps**, **1.080 fotogramas**, 3,03 MB. Sin pista de audio: la historia se entiende mediante imagen y rótulos.

Cinco escenas narrativas muestran las cuatro fases biológicas y el reinicio del ciclo. La cuarta tiene dos planos: la salida de la crisálida y el primer vuelo. El plano final vuelve al encuadre de apertura.

| Tiempo | Escena | Qué cuenta |
|---|---|---|
| 00:00–00:07,5 | 1. El huevo | Un huevo sobre una hoja. |
| 00:07,5–00:15,5 | 2. La oruga | Eclosiona, come hojas y crece. |
| 00:15,5–00:23 | 3. La crisálida | Se forma la crisálida y ocurre la transformación. |
| 00:23–00:35,5 | 4. La mariposa | Sale con las alas plegadas; en el segundo plano aparece con las alas abiertas y alza el vuelo. |
| 00:35,5–00:45 | 5. Un nuevo huevo | La puesta reinicia el ciclo. |

## Herramientas y flujo

1. **ImageGen:** una lámina coherente de seis dibujos. Doodle básico, tinta negra y rellenos en cel shading, con la misma hoja verde y el mismo diseño de mariposa. No se llamó al agente Dibujante-bocetos.
2. **Pillow y SciPy:** recorte, encuadre sobre blanco y limpieza de la textura casi blanca del papel, fuera de las ilustraciones. Maestras de trabajo de 960 × 540; el render final de TrazoStudio se hizo directamente a Full HD.
3. **TrazoStudio Headless (H4):** importación, simulación y aceptación de máscara neutra, extracción de tinta y color, organización por zonas semánticas, simulación de compactación y exportación de SVG, proyecto editable y MP4 con mano visible. Se comprobó que la organización conservó los recorridos y que el orden quedó guardado en cada SVG y .trazo.
4. **FFmpeg y Pillow:** rótulos, montaje, fundido final y codificación del MP4. **FFprobe y FFmpeg** verificaron la duración, todos los fotogramas y la decodificación completa.

## Tiempos medidos

Segundos transcurridos por operación, redondeados. Las dos columnas de archivo miden la espera del trabajo de exportación, no el preflight ni la descarga. El tiempo de MP4 es la espera a que el trabajo termine: no separa renderizado de codificación. Generación inicial, decisiones manuales, montaje y revisión final no se cronometraron por separado.

| Plano | Importar | Máscara y extracción | Orden | Simular compactación | SVG | .trazo | MP4 |
|---|---:|---:|---:|---:|---:|---:|---:|
| El huevo | 0,49 | 0,78 | 0,07 | 0,79 | 0,46 | 0,46 | 17,23 |
| La oruga | 0,05 | 1,03 | 0,15 | 1,67 | 0,47 | 0,47 | 19,05 |
| La crisálida | 0,03 | 0,85 | 0,09 | 0,43 | 0,47 | 0,46 | 17,69 |
| La mariposa emerge | 0,08 | 1,32 | 0,13 | 1,60 | 0,46 | 0,47 | 18,58 |
| Primer vuelo | 0,04 | 0,98 | 0,12 | 2,55 | 0,47 | 0,47 | 12,23 |
| El ciclo vuelve a empezar | 0,04 | 1,12 | 0,18 | 1,54 | 0,47 | 0,47 | 23,56 |
| **Suma por operación** | **0,74** | **6,09** | **0,74** | **8,59** | **2,79** | **2,79** | **108,34** |

## Orden semántico y compactación

Los grupos describen el orden de revelado. Cuando un contorno abarca varias partes conectadas, se mantiene como un recorrido y se asigna a un solo grupo.

| Plano | Recorridos | Grupos en orden (cantidad) | Segmentos de la simulación |
|---|---:|---|---|
| El huevo | 2 | Huevo (1) → Nervaduras (1) | 44 → 40 (no aplicada) |
| La oruga | 34 | Cabeza y gesto (22) → Segmentos y patas (11) → Hoja mordida (1) | 113 → 103 (no aplicada) |
| La crisálida | 5 | Silueta de la crisálida (1) → Sujeción y rama (4) | 44 (sin propuesta) |
| La mariposa emerge | 44 | Crisálida abierta (12) → Cabeza y alas plegadas (27) → Rama y hoja (5) | 109 → 104 (no aplicada) |
| Primer vuelo | 30 | Rostro y cuerpo (14) → Alas superiores (8) → Alas inferiores (8) | 84 → 66 → 63 (no aplicada) |
| El ciclo vuelve a empezar | 31 | Mariposa (25) → Hoja (4) → Un nuevo huevo (2) | 105 → 90 (no aplicada) |

No se aplicaron propuestas con advertencias de cobertura o continuidad. El objetivo era preservar la fidelidad del dibujo, no bajar el contador de segmentos a cualquier precio.

## Color, integridad y alcance

- Se revisaron las seis capas de color: **0 píxeles transparentes** entre **241.896 píxeles de color intenso** en las maestras (diferencia de canales ≥55 y máximo >190). Esta medición no equivale a igualdad de todos los píxeles ni detecta toda diferencia de color.
- Los dos huevos, los verdes de hoja y crisálida y los tonos naranja y crema de las alas se comprobaron también en fotogramas decodificados del MP4 final. El fondo quedó transparente en las capas de color. No hizo falta modificar el filtro que había descartado el charco en la prueba anterior.
- Entre inicio y final, la diferencia media absoluta del encuadre de retorno fue **0,23 niveles RGB** en una escala 0–255. No se afirma identidad píxel a píxel.
- Headless generó los planos animados sin abrir Studio. El montaje final fue externo: este ensayo no demuestra un motor multiescena dentro de TrazoStudio.
- El fichero se verificó contra los [límites de vídeo de X](https://help.x.com/en/using-x/x-videos), sin subirlo a X. Referencia educativa: [Smithsonian Gardens, About Butterflies](https://gardens.si.edu/learn/for-educators/cultivating-habitat/butterfly-gardening/about-butterflies/).

**SHA-256 del MP4:** `4f5c21660b3eac227d46174e3d2e658f692ad71904759a15be99b9cda40784b9`
