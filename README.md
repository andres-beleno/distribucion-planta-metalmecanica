# Distribución de planta · Taller metalmecánico: antes y después (propuesta en U)

Levantamiento en 3D con **SketchUp** de la situación actual (AS-IS) de un taller metalmecánico en Santa Marta que fabrica estructuras y mobiliario en acero inoxidable, y **propuesta de redistribución en U** (TO-BE) que ordena el recorrido del producto desde la recepción hasta el despacho.

Curso **Diseño de Instalaciones y Gestión Energética** (Ingeniería Industrial, Universidad del Magdalena, 2026-II), trabajo en grupo.

**[▶ Ver galería interactiva y video antes/después](https://andres-beleno.github.io/distribucion-planta-metalmecanica/)**

![Vista aérea de la propuesta](renders/aerea-despues.jpg)

## Distribución actual vs. propuesta en U

| Antes (AS-IS) | Después (propuesta en U) |
|---|---|
| ![](renders/plano-antes.jpg) | ![](renders/plano-despues-U.jpg) |
| ![](renders/aerea-antes.jpg) | ![](renders/aerea-despues.jpg) |
| ![](renders/fachada-antes.jpg) | ![](renders/fachada-despues.jpg) |
| ![](renders/laser-antes.jpg) | ![](renders/laser-despues.jpg) |
| ![](renders/pasillo-central-antes.jpg) | ![](renders/pasillo-central-despues.jpg) |
| ![](renders/celda-inox-antes.jpg) | ![](renders/celda-inox-despues.jpg) |
| ![](renders/calidad-pt-antes.jpg) | ![](renders/calidad-pt-despues.jpg) |
| ![](renders/servicios-antes.jpg) | ![](renders/servicios-despues.jpg) |
| ![](renders/patio-antes.jpg) | ![](renders/patio-despues.jpg) |

Video: [`video-antes-despues.mp4`](video-antes-despues.mp4)

## Cómo se construyó

1. **Levantamiento sin planos:** videos y fotos del local para estimar medidas, con la caja del medidor eléctrico como referencia de escala (planta ≈ 11 × 32 m).
2. **Validación en sitio:** visita técnica con un formato de medición por zona y una entrevista con el dueño sobre el proceso.
3. **Modelo AS-IS zona por zona:** fachada, zona comercial, corte y doblado, armado, soldadura, oficina y patio, con maquinaria, racks, materiales y señalización.
4. **Propuesta TO-BE en U:** 13 zonas definidas (A1–A13), cortadora láser CNC integrada al flujo, pasillo central demarcado como ruta de evacuación, zona propia de calidad/empaque/producto terminado y zona de servicios para el personal.

## Flujo del producto en la propuesta

```
Recepción y pesaje → Corte láser CNC → Corte y cizalla → Doblado → Pre-armado → TIG → Pulido → Calidad → Empaque y PT → Despacho
```

## Hallazgos que motivan la propuesta

- El acero inoxidable es el **cuello de botella** del proceso.
- Productos grandes terminados se acumulan al fondo de la planta y ocupan área útil.
- La circulación y la ruta de evacuación necesitan reorganizarse y volver a señalizarse.
- Producción por pedido, sin procesos estandarizados: oportunidad para estandarizar y medir tiempos.

## Herramientas

SketchUp (modelos AS-IS y TO-BE, escenas) · Ruby (script de modelado con texturas tomadas de fotos reales) · Python + ffmpeg (video)

---
Andrés Beleño · Ingeniería Industrial · Universidad del Magdalena
