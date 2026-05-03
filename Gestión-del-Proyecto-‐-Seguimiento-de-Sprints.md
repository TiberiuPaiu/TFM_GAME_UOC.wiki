# Gestión Ágil del Proyecto - Seguimiento de Sprints

Este documento contiene la planificación, revisión y retrospectiva de cada sprint del proyecto, siguiendo la metodología Scrum. Cada sección incluye objetivos, cumplimiento, feedback del tutor y acciones a implementar.

## Tabla de Sprints

| Sprint | Duración | Fecha(s) | PEC | Fecha entrega PEC |
|--------|----------|----------|-----|-----------------|
| Sprint 1 – Análisis y definición | 26 días | 18 feb – 15 mar | PEC1 | 15 mar |
| Sprint 2 – Sistema base del juego | 14 días | 15 mar – 29 mar | PEC2 | 12 abr |
| Sprint 3 – Sistema de mapas y niveles | 14 días | 29 mar – 12 abr | PEC2 | 12 abr |
| Sprint 4 – Enemigos e IA | 11 días | 12 abr – 23 abr | PEC3 | 3 may |
| Sprint 5 – Boss final | 10 días | 23 abr – 3 may | PEC3 | 3 may |
| Sprint 6 – Mejora, pruebas y optimización | 12 días | 3 may – 31 may | PEC4 | Entrega final |
| Sprint 7 – Documentación y defensa | 15 días | 3 may – 31 may | PEC4 | Entrega final |

---



## Sprint 1 – Análisis y definición

### 1. Sprint Planning

**Objetivos del sprint:**

- [X] Definición del alcance del proyecto
- [X] Planificación del proyecto
- [X] Análisis de Requisitos
- [X] Boceto inicial del juego
- [X] Redacción de memoria


 Objetivo | Observaciones |
|----------|--------------|
| Definición del alcance del proyecto | Se completó correctamente. |
| Planificación del proyecto | Planificación realista. |
| Análisis de requisitos | Bien  |
| Boceto inicial del juego | Correcto. |
| Redacción de memoria | Ligeras mejoras como el incluir pies de foto en todas las imágenes o mejorar mas la biografía o En el estado de arte, al hablar de los referentes, he echado en falta una tabla donde compares aspectos de estos juegos y qué extraes de ellos para el tuyo. |

---

## 2. Feedback del tutor

* La Introducción y justificación establecen de forma clara qué quieres hacer.
* Los objetivos son claros y asumibles. Describes bien qué tipo de experiencia quieres para el jugador y qué quieres conseguir con el trabajo. 
* Tan solo ha faltado, si lo consideras oportuno, incluir objetivos secundrios no imprescindibles. 
* Justificas muy bien, desde el apartado 1.3, el uso de Unity, su impacto, sus iniciativas, etc. Y, como te dije, describes muy bien la importancia, y trabajo imposible de llevar a cabo, que requiere hacer un estudio sobre la accesibilidad en un videojuego. 
* Nada que comentar de la metodología y planificación. 
* En el estado de arte, al hablar de los referentes, he echado en falta una tabla donde compares aspectos de estos juegos y qué extraes de ellos para el tuyo. Y si incluyes alguno más, mejor, pero no es necesario. 
* Aspectos formales: piensa en incluir pies de foto en todas las imágenes indicando de qué se trata, así como la fuente. 
* Hay aspectos que no puedo evaluarlos ahora porque la plantilla no me deja, pero que sepas que estas adelantando bastante trabajo. Bien hecho. 
* En el texto tienes que indicar las fuentes que has utilizado para escribir. Es decir, hay muchos puntos donde has utilizado artículos, webs, etc. para informarte y no lo indicas directamente. Por ejemplo, en el apartado 1.3 me ha faltado incluir algún tipo de referencia utilizada para escribirlo, lo mismo en el estado del arte. Aunque no sea un aspecto con mucho peso, tiene un impacto sobre la nota, y sobre la valoración general. Cuanto más cuidados estén estos aspectos secundarios, mejor.
* Piensa que no es suficiente con indicarlos en la bibliografía. Y esta debe seguir un estilo de citación que puede ser Vancouver o APA, como se indica en el enunciado de la PEC1. Se debe mantener uno mismo en todo el trabajo y el modo de citación, tanto en el texto como en la biografía debe ser el adecuado. En muchos casos se espera a las revisiones finales para hacer esto, pero mi consejo es hacerlo desde el principio, así eliminas mucho trabajo. Si necesitas algo de guía con esto, me lo comentas. 
* Por lo demás, el trabajo que has hecho hasta el momento es estupendo. 
---

## 3. Ajustes / Acciones a implementar

| Área afectada | Acción propuesta | Responsable | Fecha estimada |
|---------------|----------------|------------|----------------|
| Estado del arte | Crear tabla comparativa de juegos y el mío  | Tiberiu | Sprint 2 |
| Documentación | Añadir pies de imagen | Tiberiu | Sprint 2 |
| Bibliografía | Aplicar formato APA o Vancouver | Tiberiu | Sprint 2 |
| Citación | Insertar referencias en el texto | Tiberiu | Sprint 2 |

---

## 4. Observaciones adicionales

- El sprint se ha completado con éxito y cumple los objetivos principales.  
- El feedback del tutor es positivo.  
- Se identifican mejoras principalmente en aspectos académicos como el formato.  
- No hay bloqueos técnicos, pero sí pequeños cabios para realizarse en la documentación  en el siguiente sprint.  

---

## 5. Sprint Retrospective

**Qué ha ido bien**  
- Buena planificación inicial  
- Objetivos claros y alcanzables  
- Feedback positivo del tutor  

**Qué no ha ido bien**  
- Falta de citación desde el inicio  
- Aplicar normas APA
- En el estado del arte añadir una tabla donde se compara aspectos de los juegos seleccionados  y qué extrae de ellos para el juego a crear  

**Qué mejorar en el siguiente sprint**  
- Aplicar normas APA desde el principio  
- Añadir más análisis comparativo de juegos 


---

## Sprint 2 – Sistema base del juego

---

### 1. Sprint Planning

**Objetivos del sprint:**

- [x] Configurar proyecto en Unity  
- [x] Crear escena inicial y menú principal  
- [x] Implementar movimiento básico del jugador  

---

### ¿Se cumplieron los objetivos?

| Objetivo | Cumplido | Observaciones |
|----------|----------|---------------|
| Configuración del proyecto | Sí | Proyecto Unity funcional correctamente estructurado |
| Escena y menú | Sí | Menú principal operativo y funcional |
| Movimiento del jugador | Sí | Implementado correctamente, pendiente de mejoras visuales |

---

### 2. Feedback del tutor

#### Aspectos técnicos y de desarrollo
- Se detecta falta de animaciones en el movimiento del jugador.
- Problemas de visibilidad en los proyectiles (shurikens).
- La interfaz presenta elementos borrosos, probablemente debido a un filtro de textura inadecuado (se recomienda usar Point/Sharp).

#### Aspectos de diseño y arte
- Se recomienda utilizar una tipografía más acorde al estilo visual del juego.
- Mejorar la coherencia visual general del proyecto.

#### Aspectos de documentación
- Las referencias bibliográficas siguen siendo algo escasas, aunque es un aspecto secundario en esta fase del proyecto.
- Es necesario mantener una progresión constante en la mejora de las citas y bibliografía.

####  Observaciones positivas del tutor
- Los cambios solicitados en la primera entrega han sido correctamente aplicados, especialmente en el **estado del arte**, que ahora es más claro y estructurado.
- La inclusión de la tabla comparativa mejora significativamente la comprensión de los referentes utilizados.
- El desarrollo de los apartados 3 y 4 es completo y está bien trabajado.
- La planificación general del proyecto es adecuada y coherente con el nivel de avance actual.
- No se detectan problemas técnicos relevantes en esta fase.


### 3. Ajustes / Acciones a implementar

| Área afectada | Acción propuesta | Responsable | Fecha estimada |
|---------------|----------------|-------------|----------------|
| Animación | Revisar e implementar correctamente todas las animaciones del jugador | Tiberiu | Sprint 3 |
| Visual | Cambiar el color de los proyectiles para mejorar su visibilidad | Tiberiu | Sprint 3 |
| UI | Sustituir la tipografía por una más acorde al estilo del juego | Tiberiu | Sprint 3 |
| UI | Ajustar el filtro de las texturas de la interfaz a Point/Sharp para mejorar la nitidez | Tiberiu | Sprint 3 |
| Documentación | Incrementar progresivamente las referencias bibliográficas en el documento | Tiberiu | Sprint 3 |

---

### 4. Observaciones adicionales

- Se han aplicado los cambios indicados en la primera entrega, especialmente en el **estado del arte**, el cual ahora presenta una estructura más clara y comprensible.
- La inclusión de la tabla comparativa mejora significativamente la interpretación de las referencias y la inspiración del proyecto.
- El sistema base del juego está correctamente implementado y constituye una base sólida para la siguiente fase de desarrollo.
- Los principales aspectos de mejora se centran en la memoria .


---

## 5. Sprint Retrospective

---

### Qué ha ido bien

- El desarrollo del sistema base del juego ha avanzado correctamente y sin bloqueos técnicos importantes.
- La implementación del movimiento del jugador y la estructura inicial del proyecto en Unity ha sido estable.
- Se ha recibido feedback útil del tutor que permite mejorar aspectos visuales y de experiencia de usuario.
- El proyecto cuenta ya con una base funcional sólida sobre la que seguir construyendo.

---

### Qué no ha ido bien

- El sistema de animaciones del jugador  requiere mejoras.
- La interfaz de usuario presenta problemas de nitidez .
---

### Qué mejorar en el siguiente sprint

- Implementar correctamente todas las animaciones del personaje para mejorar la sensación de movimiento.
- Ajustar el diseño visual de los proyectiles para mejorar su legibilidad durante el juego.
- Cambiar la tipografía por una más acorde al estilo artístico del proyecto.
- Mejorar la nitidez la interfaz de usuario.
- Continuar mejorando la documentación y referencias académicas.

## Sprint 3 – Sistema de mapas y niveles

---

### 1. Sprint Planning

**Objetivos del sprint:**

- [x] Crear sistema de mapas desde ficheros externos  
- [x] Implementar transición entre niveles  
- [x] Configurar biomas visuales por nivel  

---

### ¿Se cumplieron los objetivos?

| Objetivo | Cumplido | Observaciones |
|----------|----------|---------------|
| Sistema de mapas | Sí | Implementado correctamente mediante ficheros externos |
| Transición de niveles | Sí | Funcionamiento correcto entre escenas/niveles |
| Biomas por nivel | Sí | Aplicados y diferenciados visualmente |

---

### 2. Feedback del tutor

| Comentario | Acción a realizar |
|------------|------------------|
| Los cambios realizados son positivos y más adecuados para el tipo de proyecto planteado | Continuar en esta línea de mejora, manteniendo coherencia entre diseño y mecánicas |

---

### 3. Ajustes / Acciones a implementar

| Área afectada | Acción propuesta | Responsable | Fecha estimada |
|---------------|----------------|-------------|----------------|
| Desarrollo | Avanzar en la implementación de mejoras indicadas en la PEC2 | Tiberiu | Sprint 4 |
| Entregable | Preparar una build jugable para la siguiente entrega | Tiberiu | Sprint 4 |
| Documentación | Incrementar progresivamente las referencias bibliográficas en el documento | Tiberiu | Sprint 3 |

---

### 4. Observaciones adicionales

- Las decisiones tomadas en esta fase son coherentes con el diseño planteado inicialmente.
- El siguiente paso clave será la consolidación del proyecto en una **versión jugable estable (build)** para evaluación.
---

## Sprint 4 – Enemigos e IA

### 1. Sprint Planning

**Objetivos del sprint:**

- [X] Generar enemigos en puntos distintos del mapa.  
- [X] Implementar IA básica de ataque hacia el jugador.  
- [X] Configurar daño recibido por jugador y enemigos.  

**¿Se cumplieron los objetivos?**  

| Objetivo | Cumplido (Sí/No) | Observaciones |
|----------|-----------------|---------------|
| Generación de enemigos |  |  |
| IA de ataque |  |  |
| Daño jugador/enemigos |  |  |

### 2. Feedback del tutor

| Comentario | Acción a realizar |
|------------|-----------------|
|  |  |

### 3. Ajustes / Acciones a implementar

| Área afectada | Acción propuesta | Responsable | Fecha estimada |
|---------------|----------------|------------|----------------|
|  |  |  |  |

### 4. Observaciones adicionales

-  

---

## Sprint 5 – Boss final

### 1. Sprint Planning

**Objetivos del sprint:**

- [X] Crear el boss final en el centro del mapa.  
- [X] Implementar ataques de proyectiles variados.  
- [X] Configurar barra de vida del boss.  

**¿Se cumplieron los objetivos?**  

| Objetivo | Cumplido (Sí/No) | Observaciones |
|----------|-----------------|---------------|
| Crear boss |  |  |
| Ataques de proyectiles |  |  |
| Barra de vida |  |  |

### 2. Feedback del tutor

| Comentario | Acción a realizar |
|------------|-----------------|
|  |  |

### 3. Ajustes / Acciones a implementar

| Área afectada | Acción propuesta | Responsable | Fecha estimada |
|---------------|----------------|------------|----------------|
|  |  |  |  |

### 4. Observaciones adicionales

-  

---

## Sprint 6 – Mejora, pruebas y optimización

### 1. Sprint Planning

**Objetivos del sprint:**

- [ ] Revisar errores del juego y corregir bugs.  
- [ ] Optimizar rendimiento y animaciones.  
- [ ] Ajustar balance de enemigos y boss.  

**¿Se cumplieron los objetivos?**  

| Objetivo | Cumplido (Sí/No) | Observaciones |
|----------|-----------------|---------------|
| Corrección de errores |  |  |
| Optimización |  |  |
| Balance del juego |  |  |

### 2. Feedback del tutor

| Comentario | Acción a realizar |
|------------|-----------------|
|  |  |

### 3. Ajustes / Acciones a implementar

| Área afectada | Acción propuesta | Responsable | Fecha estimada |
|---------------|----------------|------------|----------------|
|  |  |  |  |

### 4. Observaciones adicionales

-  

---

## Sprint 7 – Documentación y defensa

### 1. Sprint Planning

**Objetivos del sprint:**

- [ ] Completar la memoria del TFM.  
- [ ] Preparar presentación y defensa.  
- [ ] Subir el proyecto final a GitHub.  

**¿Se cumplieron los objetivos?**  

| Objetivo | Cumplido (Sí/No) | Observaciones |
|----------|-----------------|---------------|
| Memoria del TFM |  |  |
| Presentación |  |  |
| Subir proyecto |  |  |

### 2. Feedback del tutor

| Comentario | Acción a realizar |
|------------|-----------------|
|  |  |

### 3. Ajustes / Acciones a implementar

| Área afectada | Acción propuesta | Responsable | Fecha estimada |
|---------------|----------------|------------|----------------|
|  |  |  |  |

### 4. Observaciones adicionales