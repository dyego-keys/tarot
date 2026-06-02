# Consulta a la tarotista

**Historia de usuario:**
Como usuario de mi app, quiero hacer una pregunta a la tarotista y que ella me interprete las cartas que salgan.

---

## Regla 1: El usuario debe poder formular una pregunta antes de que se repartan las cartas

- **Ejemplo:** La vez que un usuario escribió "¿Encontraré trabajo este mes?" y la tarotista procedió a repartir las cartas antes de dar respuesta.
- **Ejemplo:** La vez que un usuario preguntó "¿Mi relación tiene futuro?" y las cartas se tiraron en base a esa pregunta concreta.
- **Ejemplo:** La vez que un usuario escribió "¿Debo aceptar ese trabajo en otra ciudad?" y la lectura entera giró en torno a esa decisión.
- **Contra-ejemplo:** La vez que un usuario escribió una pregunta muy larga con muchos detalles personales y el sistema la aceptó sin límite de extensión.
- **Contra-ejemplo:** La vez que un usuario escribió exactamente dos palabras ("¿Habrá amor?") y eso fue suficiente para iniciar la tirada.

---

## Regla 2: La pregunta debe estar escrita en español y ser una frase de al menos dos palabras

- **Ejemplo:** La vez que un usuario escribió "Will I find love?" en inglés y el sistema rechazó la pregunta pidiéndole que la reformulara en español.
- **Ejemplo:** La vez que un usuario escribió solo el emoji 🌙 y el sistema no permitió continuar hasta que ingresara una frase válida.
- **Ejemplo:** La vez que un usuario escribió una sola palabra ("trabajo") y el sistema le indicó que necesitaba formular una pregunta completa.
- **Contra-ejemplo:** La vez que un usuario incluyó una palabra en otro idioma dentro de una frase en español ("¿Tendrá future mi relación?") y el sistema lo aceptó por ser mayoritariamente español.
- **Contra-ejemplo:** La vez que un usuario usó signos de interrogación opcionales ("Quiero saber si encontraré trabajo") y el sistema lo aceptó como frase válida aunque no fuera una pregunta gramatical estricta.

---

## Regla 3: El usuario puede solicitar una tirada de confirmación de 3 cartas adicionales después de la primera tirada

- **Ejemplo:** La vez que un usuario leyó su primera tirada, sintió dudas y pidió la confirmación, obteniendo 3 cartas nuevas distintas a las anteriores que reforzaron la lectura.
- **Ejemplo:** La vez que un usuario recibió la tirada de confirmación y ninguna de las 3 cartas nuevas coincidió con las 3 de la tirada original.
- **Ejemplo:** La vez que un usuario optó por no pedir la tirada de confirmación y cerró la consulta con las 3 cartas iniciales.
- **Contra-ejemplo:** La vez que un usuario pidió la tirada de confirmación y las 6 cartas en total (3 + 3) fueron todas distintas, aunque por azar dos tuvieran una temática simbólica similar.
- **Contra-ejemplo:** La vez que un usuario realizó la tirada de confirmación y el sistema generó una interpretación que incorporaba las 6 cartas en conjunto, no solo las 3 nuevas.

---

## Regla 4: Las cartas solo se leen por su valor nominal, sin considerar posición invertida

- **Ejemplo:** La vez que salió "La Luna" y la tarotista la interpretó por su significado recto, sin importar si la carta habría salido invertida en un mazo físico.
- **Ejemplo:** La vez que salió "El Diablo" y la interpretación usó el significado nominal completo de la carta, incluyendo sus matices más complejos, sin suavizarlo por inversión.
- **Ejemplo:** La vez que en una tirada de 3 cartas las tres salieron con sus significados nominales y la narrativa se construyó en base a eso.
- **Contra-ejemplo:** La vez que una carta con significado pesado (como "La Torre") fue interpretada con toda su carga simbólica nominal, sin atenuarla por ausencia de inversión.
- **Contra-ejemplo:** La vez que el sistema usó el mismo significado base de "El Mago" tanto en una consulta de amor como en una de trabajo, adaptando el encuadre a la pregunta pero sin alterar el valor nominal.

---

## Regla 5: La tarotista debe interpretar las cartas en relación directa a la pregunta formulada, usando el sistema Rider-Waite-Smith

- **Ejemplo:** La vez que el usuario preguntó por su situación laboral y la tarotista relacionó cada carta con aspectos de carrera, decisiones profesionales y entorno de trabajo.
- **Ejemplo:** La vez que el usuario preguntó por su salud y la tarotista interpretó los símbolos de las cartas en términos de bienestar, energía y cuidado personal.
- **Ejemplo:** La vez que el usuario preguntó sobre un conflicto familiar y la tarotista usó las cartas para hablar de dinámicas de relación, comunicación y resolución.
- **Contra-ejemplo:** La vez que salió "La Torre" y la tarotista la interpretó como cambio disruptivo tanto en una consulta de amor como en una de finanzas, adaptando el encuadre a la pregunta aunque el significado base Rider-Waite-Smith sea siempre el mismo.
- **Contra-ejemplo:** La vez que la interpretación mencionó un tema que el usuario no preguntó (ej. dinero, cuando preguntó por amor) porque una carta lo sugería como contexto de fondo, y eso se consideró válido como lectura integral.

---

## Regla 6: La tarotista utiliza el historial de tiradas del usuario para enriquecer y relacionar interpretaciones futuras

- **Ejemplo:** La vez que un usuario preguntó sobre su situación laboral por segunda vez y la tarotista relacionó la nueva tirada con los temas que habían aparecido en la consulta anterior.
- **Ejemplo:** La vez que un usuario preguntó sobre amor y la tarotista detectó que en su historial había una consulta relacionada con autoestima, e incorporó esa energía en la lectura.
- **Ejemplo:** La vez que un usuario realizó su primera consulta y la tarotista respondió sin historial previo, basándose únicamente en las cartas actuales.
- **Contra-ejemplo:** La vez que el historial contenía una consulta de un tema completamente distinto y la tarotista lo ignoró porque no era relevante para la nueva pregunta.
- **Contra-ejemplo:** La vez que la tarotista enriqueció la respuesta con contexto del historial sin revelarle al usuario que estaba usando consultas pasadas.

---

## Regla 7: La interpretación debe entregarse como un texto cohesivo de tono misterioso y mínimo dos párrafos, acompañado de las imágenes de las cartas

- **Ejemplo:** La vez que salieron tres cartas y la tarotista ofreció un relato de dos párrafos que las conectaba entre sí, con imágenes de cada carta visibles al lado del texto.
- **Ejemplo:** La vez que el usuario recibió una lectura que empezaba con "El momento actual muestra..." y terminaba con "En conclusión, las cartas sugieren...", con un tono evocador y enigmático a lo largo de todo el texto.
- **Ejemplo:** La vez que la tarotista usó expresiones como "sin embargo", "a su vez" y "esto se complementa con" para hilar las cartas en vez de listarlas por separado, manteniendo el tono misterioso.
- **Contra-ejemplo:** La vez que la tarotista mencionó brevemente cada carta por separado al inicio y luego ofreció una síntesis global al final, y ese formato se aceptó como suficientemente cohesivo siempre que sumara al menos dos párrafos.
- **Contra-ejemplo:** La vez que la interpretación fue más extensa de lo usual porque las tres cartas tenían una tensión simbólica compleja, y eso fue válido sin importar la extensión máxima.

---

## Regla 8: Es requisito que el usuario pueda iniciar una nueva consulta sin que la anterior interfiera

- **Ejemplo:** La vez que un usuario terminó de leer su primera lectura, hizo click en "Nueva consulta" y pudo formular una pregunta completamente distinta con un nuevo mazo barajado.
- **Ejemplo:** La vez que un usuario realizó cinco consultas en la misma sesión y cada una fue tratada de forma independiente en cuanto a las cartas, sin que las tiradas anteriores influyeran en las nuevas.
- **Ejemplo:** La vez que un usuario cerró la app a la mitad de una lectura, la volvió a abrir y pudo empezar una consulta nueva desde cero sin rastros de la anterior.
- **Contra-ejemplo:** La vez que el sistema usó el historial de consultas previas para dar contexto a la nueva interpretación, sin que eso afectara la independencia de la tirada.
- **Contra-ejemplo:** La vez que la app indicó cuántas consultas le quedaban disponibles al usuario al iniciar una nueva consulta, sin bloquear ni condicionar la tirada activa.

---

## Regla 9: El acceso a consultas está limitado según el plan del usuario

- **Ejemplo:** La vez que un usuario con plan libre intentó hacer su cuarta consulta del día y el sistema le informó que había alcanzado su límite, ofreciéndole suscribirse al plan premium.
- **Ejemplo:** La vez que un usuario con plan premium realizó 50 consultas en un día sin inconvenientes, con 50 disponibles aún.
- **Ejemplo:** La vez que un usuario con plan libre realizó sus 3 consultas permitidas en días distintos y el sistema las contabilizó correctamente.
- **Contra-ejemplo:** La vez que un usuario con plan libre tenía 1 consulta disponible, realizó la tirada de confirmación dentro de esa misma consulta, y eso no contó como una segunda consulta sino como parte de la misma.
- **Contra-ejemplo:** La vez que un usuario con plan premium llegó a las 100 consultas diarias y el sistema le informó el límite, pero le permitió continuar al día siguiente sin perder su suscripción.

---

## Regla 10: El historial de lecturas es de uso interno del sistema y el usuario no puede revisitar lecturas pasadas

- **Ejemplo:** La vez que un usuario intentó buscar una lectura que había recibido la semana anterior y no encontró ninguna opción en la app para acceder a ella.
- **Ejemplo:** La vez que un usuario repitió exactamente la misma pregunta que había hecho antes y recibió una nueva tirada con nuevas cartas, aunque la interpretación tomó en cuenta la tirada anterior.
- **Ejemplo:** La vez que la tarotista enriqueció una respuesta usando el historial interno sin que el usuario supiera que se estaba usando ese contexto.
- **Contra-ejemplo:** La vez que la app mostró al usuario el texto de su pregunta anterior como sugerencia para reformularla en la nueva consulta, sin mostrar las cartas ni la interpretación de esa lectura pasada.
- **Contra-ejemplo:** La vez que el sistema informó al usuario cuántas consultas había realizado en total, sin revelar el contenido de ninguna de ellas.
