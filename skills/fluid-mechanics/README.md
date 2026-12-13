# Skill `fluid-mechanics` para Claude Code

## Qué es

Una *skill* de Claude Code que convierte a Claude en tutor y referencia de mecánica de fluidos de nivel de posgrado. Sirve para resolver dudas, derivar ecuaciones, preparar exámenes, comprobar resultados numéricos y tener contexto físico para CFD o *machine learning* aplicado a fluidos. Cubre seis bloques:

| Parte | Tema |
|---|---|
| FM1 | Principios y ecuaciones fundamentales (cálculo vectorial, conservación, vorticidad, transporte molecular, laplaciano y EDP, acústica) |
| FM2 | Flujo incompresible no viscoso (Bernoulli, Venturi, Pitot, Cp, flujo potencial) |
| FM3 | Flujo compresible no viscoso (choques normales y oblicuos, Prandtl-Meyer, toberas, Rayleigh/Fanno, características, transónico) |
| FM4 | Flujo viscoso y capa límite (Navier-Stokes, Blasius, calentamiento, temperatura de referencia, Baldwin-Lomax) |
| FM5 | Teoría de la turbulencia incompresible (estadística, von Kármán-Howarth, Kolmogorov, ley de 4/5, cierres, intermitencia) |
| FM6 | Turbulencia compresible isótropa (dilatación, descomposición de Helmholtz, modos de Kovasznay, *shocklets*, regímenes) |

Claude responde en el idioma del usuario (en español si le escribes en español) y cita las diapositivas con el formato `[FM3 p.412]` (parte y número de diapositiva).

## Origen

Basada en el curso de diapositivas **"Fluid Mechanics: A Comprehensive Foundation"** de **Shuiwang Ji** (Texas A&M University): https://divelab.github.io/fluid/

Cita sugerida (clave BibTeX `ji2027fluid`):

```bibtex
@misc{ji2027fluid,
  author       = {Shuiwang Ji},
  title        = {Fluid Mechanics: A Comprehensive Foundation},
  howpublished = {Lecture slides, Texas A\&M University},
  url          = {https://divelab.github.io/fluid/}
}
```

Las diapositivas siguen a su vez a Anderson y Cadou (*Fundamentals of Aerodynamics*), Anderson (*Modern Compressible Flow*), Monin y Yaglom (*Statistical Fluid Mechanics*) y Donzis (cap. 10 de Larsson y Zhong, *Turbulence and Transition in Supersonic and Hypersonic Flows*).

## Cómo se construyó

1. **Haiku leyó**: un modelo rápido extrajo notas de cada bloque del texto de las diapositivas.
2. **Sonnet estudió**: un modelo intermedio verificó esas notas contra el texto original diapositiva por diapositiva, rederivó ecuaciones, recalculó los ejemplos numéricos y escribió una guía de estudio por parte con un registro de errores.
3. **Opus integró**: un modelo superior organizó las guías en esta skill (referencias por parte, hoja de ecuaciones, conexiones entre partes, glosario y notación, registro de errores consolidado y banco de preguntas).
4. **Auditoría Fable**: revisión independiente de la skill integrada.
5. **Correcciones de Opus** (aplicadas): se corrigieron las erratas y citas señaladas por la auditoría (exponente de decaimiento de Kolmogorov, constantes del espectro de presión, citas de Biot-Savart y del potencial linealizado, exponente de Prandtl en la esfera, recuento de diapositivas), se depuró el registro de erratas, se dividió FM5 en dos archivos para respetar el límite de lectura, y se añadieron un glosario inglés-español, la sección de Pitot y tablas comparativas de FM3, contenido nuevo de FM5 (aceleración, vorticidad y presión; turbulencia 2-D, flujo filtrado, Favre, ondas en medios aleatorios; tensores isótropos) y problemas numéricos resueltos.

## Estructura

```
fluid-mechanics/
├── SKILL.md                         # instrucciones para Claude (cuándo usarla, protocolo de respuesta, modo tutor)
├── README.md                        # este archivo
└── references/
    ├── FM1-fundamentals.md ... FM6-compressible-turbulence.md   # una referencia densa por parte
    │                                (FM5 está dividida en FM5a-turbulence-statistics-decay.md y FM5b-turbulence-closures-small-scales.md)
    ├── equations-cheatsheet.md      # ecuaciones más usadas, con hipótesis y citas
    ├── cross-connections.md         # cómo se conectan las partes, glosario, tabla de notación, glosario inglés-español
    ├── source-issues.md             # erratas y ambigüedades de las diapositivas, con la forma probable correcta
    └── self-test.md                 # banco de preguntas (básico / intermedio / avanzado) con respuestas, citas y problemas numéricos
```

## Instalación

Copia la carpeta a tu directorio personal de skills de Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -r fluid-mechanics ~/.claude/skills/fluid-mechanics
```

(Para usarla solo en un proyecto, cópiala en `.claude/skills/fluid-mechanics` dentro del proyecto.) Reinicia Claude Code; la skill se activa sola cuando preguntas sobre mecánica de fluidos, o puedes pedirla explícitamente ("usa la skill fluid-mechanics", "examíname sobre ondas de choque").

## Aviso

- Esta skill **no redistribuye las diapositivas** ni su texto completo: contiene notas de estudio, resúmenes, ecuaciones y referencias a números de diapositiva. Para el material original, consulta https://divelab.github.io/fluid/.
- Las notas se verificaron con cuidado, pero pueden contener errores. Los puntos dudosos están marcados (`[reconstructed]`, niveles de confianza) y las erratas detectadas en las diapositivas se recogen en `references/source-issues.md`.
- No es material oficial del autor del curso.
