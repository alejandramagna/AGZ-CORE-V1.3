App. AGZ · de la versión 1.2 a la 1.3

# Núcleo AGZ: qué comparten hoy tus 9 apps

Medí las 9 apps que me enviaste (código, estilos, funciones y peso). Abajo está la tabla comparativa, lo que se puede mejorar para celular y tablet, y el paso a paso con dificultad y tiempos estimados.

## Lo más importante que encontré

**8 de 9**

apps ya tienen un mini-núcleo (`AGZ`: audio, utilidades, avisos, relojes, voz). Está copiado en cada archivo y existe en 4 versiones distintas (0.5.2, 0.6.0, 1.0.0 y 1.2). Material de Estudio casi no lo usa.

**9 versiones**

de `generarPDF`: una por app, todas parecidas pero ninguna igual. El pie del PDF tiene 8 variantes y el panel de ayuda entre 5 y 7. Ahí se pierde más tiempo hoy.

**0 KB**

de audio o imágenes incrustadas. El peso (217 a 593 KB por archivo) es solo código: 50 a 99 KB de CSS y 103 a 367 KB de JS. Los sonidos se sintetizan, así que pasan al núcleo sin costo.

**12–31 %**

del peso de 5 apps es el generador de la app de estudiante, que lleva dentro una copia del código. Es el candidato más claro a unificar.

Ajuste a lo que me contaste: la barra de pronunciación está en 3 apps (Ayuda-Memoria, Flashcards y Vocabulario), el botón de IA en 8 (todas menos Relojes) y el modo oscuro solo en Relojes. Las apps de estudiante que generas sí incluyen la barra de pronunciación.

## Tabla comparativa: qué comparten, qué se repite y qué mejorar

Cada fila es un elemento que aparece en más de una app. Las columnas 01 a 09 muestran dónde está. Las dos últimas dicen cómo está hoy y qué haría con él en la 1.3.

✓ Presente ◐ Parcial o distinto – No está Desliza la tabla hacia los lados en el celular.

| Elemento | 01 Relojes | 02 Notas | 03 Rul. S. | 04 Rul. D. | 05 Grupo | 06 Memoria | 07 Cards | 08 Vocab. | 09 Material | Cómo está hoy | En la 1.3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Las líneas de código idénticas entre apps son un mínimo: el código casi igual no se cuenta. Aun así, entre el 24 % y el 54 % de las líneas de cada app (12 % en Material de Estudio) aparecen tal cual en otras 2 o más apps.

## Peso y desorden por app

Son las cifras que explican por qué se sienten pesadas en celular y por qué cuesta mantenerlas.

| App | Archivo (KB) | JS (KB) | CSS (KB) | Líneas repetidas en otras apps | Menciones de “modal” | Sombras | Degradados | Animaciones | Reglas :hover | Gen. app estudiante (KB) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## Qué se puede mejorar para celular y para un estilo más plano

Cada punto parte de algo medido en tus archivos. Son propuestas, para que me digas cuáles te gustan.

| Tema | Hoy | Propuesta para la 1.3 |
| --- | --- | --- |

## Cómo se hace

Hay dos formas de armar un núcleo común. Te recomiendo la primera porque no cambia cómo usas y compartes tus apps hoy.

Recomendada

### A. Núcleo en archivos + app final de un solo HTML

El núcleo vive en archivos separados (estilos, audio, ayuda, exportación). Cada app solo tiene lo suyo. Un script arma el HTML final, igual al que usas ahora.

- Arreglas algo una vez y regeneras las 9 apps.
- Cada archivo sigue siendo autónomo: se comparte por correo o pendrive.
- El generador de app de estudiante usa el mismo núcleo.
- Necesitas guardar el código fuente en tu GitHub (ya usas jsDelivr desde ahí). Yo armo el ensamblado en cada sesión.

Alternativa

### B. Núcleo publicado en internet (CDN)

Las apps cargan `agz-core@1.3.0` desde jsDelivr y pesan mucho menos.

- Archivos mucho más livianos y con caché.
- Sin internet no abren, y hoy ya dependen de la red para PDF, PNG y la fuente.
- Las apps de estudiante descargables igual necesitarían llevar el núcleo adentro.
- Se puede sumar después, desde la opción A, si lo necesitas.

### Paso a paso, con dificultad y tiempo

| Fase | Qué se hace | Dificultad | Sesiones | Dónde se necesita tu ojo |
| --- | --- | --- | --- | --- |

**≈ 20–28 sesiones** de 1 a 2 horas unas **6 semanas** a ritmo de 4 sesiones por semana

Son estimaciones mías sobre lo que vi en el código, no un cálculo exacto. Lo más incierto es Material de Estudio. Puedes parar después de la fase 5 y ya tendrías una app completa en 1.3 y un núcleo probado.

## Para seguir necesito que decidas

1. Si vamos con la opción A (recomendada) o con la B.
2. Si el piloto es **Escala de Notas**, la app más simple, o prefieres otra.
3. Cuáles de las mejoras de la sección anterior quieres sí o sí. Mi sugerencia: botones planos, menos modales, hover solo en escritorio y confirmaciones dentro de la página.
4. Me llegaron 9 apps y mencionaste unas 10. Si falta alguna (por ejemplo la de quizzes), envíala para incluirla en la tabla.