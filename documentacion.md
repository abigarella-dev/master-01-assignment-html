**Autora:** Alba Bigarella Martínez  

**Máster:** Máster en Desarrollo de Aplicaciones Web

**Curso:** 2026–2027 

---

# Las Noches de Idella

## 1. Objetivos de la web

**Qué se financia.** Un cine de verano al aire libre en Elda (Alicante), con sesiones en julio y agosto y pases especiales en fiestas como los Moros y Cristianos. El objetivo es reunir **10.000 €** para el proyector, la pantalla, el sonido, las sillas, los permisos y las recompensas. *Es un proyecto ficticio: no se recauda dinero real.*

**A quién va dirigida.** A los vecinos de Elda, a las familias, a quienes vuelven al pueblo en verano y a los comercios locales que quieran participar con *food trucks* o en el mercadillo.

**Modelo de micromecenazgo.** Por **recompensas**, con opción de **donación libre**. 

Los niveles se inspiran en los oficios del calzado, la gran tradición de Elda: 

| Nivel | Aportación | Recompensa |
|---|---|---|
| Donación libre | Desde 1 € | Sin recompensa |
| Aparadora | 10 € | 1 entrada y palomitas |
| Cortador | 30 € | Abono de temporada |
| Patronista | 60 € | Abono y tu nombre en una silla |
| Maestro zapatero | 150 € | Lo anterior, un acompañante y elegir película |

Los ciudadanos también pueden **votar la ubicación** del cine, sin necesidad de aportar dinero.

## 2. Mapa del sitio

```text
index.html                  Inicio
└── html/
    ├── proyecto.html       El proyecto
    ├── recompensas.html    Recompensas
    ├── aporta.html         Aporta y votación
    └── gracias.html        Confirmación
```

Todas las páginas comparten el mismo menú de navegación, con enlaces a Inicio, Proyecto, Recompensas y Aporta. Además:

- **Inicio** enlaza a Proyecto, Recompensas, a Aporta y a la votación de ubicación localizada en Aporta.
- **Proyecto** enlaza a la votación y a Recompensas.
- **Recompensas** enlaza a Aporta para acceder directamente al formulario después de leerlas.
- **Aporta** enlaza a Recomponensas para consultarlas antes de decidir.
- **Los formularios** de Aporta envían a Gracias, que devuelve a Inicio, Proyecto y a la votación.

## 3. Decisiones de marcado

1. **Un solo `h1` fijo y uno o varios `h2` distintos en cada página.** El nombre del proyecto es siempre el `h1` y el `h2` que lo sigue indica de qué trata cada página. Así hay un único `h1` por página y no se saltan niveles.

2. **`section` y `article` según su función.** He usado `section` para los bloques temáticos con su encabezado, como la recaudación o el presupuesto. Por otro lado, he usado `article` para contenidos que se entienden por sí solos, como cada forma de colaborar o cada oficio de las recompensas, y he usado `aside` para los datos clave que complementan el contenido principal.

3. **`progress` para la recaudación.** Representa el avance hacia un objetivo, por ejemplo de 3.250 € de 10.000 €, mientras que `meter` mide un valor dentro de un rango. Lleva un `label` asociado y un texto dentro de la etiqueta.

4. **Formularios accesibles.** Cada campo tiene su `label` y se usan los tipos `email`, `tel` y `number`. Además las opciones se agrupan con `fieldset` y `legend`. Como no hay servidor, envían por `get` a `gracias.html`.

5. **`details` y `summary` para las preguntas frecuentes.** Se han utilizado para desplegar las respuestas sin JavaScript, y funcionan con teclado y lectores de pantalla. 

## 4. Declaración de uso de IA

He utilizado Claude (Anthropic) como apoyo durante el trabajo:

- Proponer ideas de temática y nombres.
- Sugerir la organización del proyecto, como la estructura de páginas.
- Ayudar a redactar los textos, los cuales he revisado y adaptado.
- Explicar y corregir errores, como una errata en el atributo `required` durante el desarrollo de la tarea.
- Crear imágenes como el póster y el vídeo de presentación para personalizar más el proyecto.

## 5. Versión publicada

https://abigarella-dev.github.io/master-01-assignment-html/

Repositorio: https://github.com/abigarella-dev/master-01-assignment-html

---