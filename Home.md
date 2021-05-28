# Proyecto Buque Insignia: Página Principal.
Te damos la bienvenida al Proyecto Buque Insignia. Consiste en el clásico juego de barcos y coordenadas, pero con un añadido. Todo programado en C.
A través de esta documentación podrás descubrir el proceso de programación e implementación de las ideas que el grupo ha ido teniendo, así como una guía de cómo jugar e interactuar con el programa.

## Índice:

### 1. [De la idea a la materia.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/1.-De-la-idea-a-la-materia)  
- 1.1. [Objetivos iniciales y su implementación dentro del proyecto.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/1.-De-la-idea-a-la-materia#11-objetivos-iniciales-y-su-implementaci%C3%B3n-en-el-proyecto)  
- 1.2. [Evolución de las ideas y diagrama de flujo.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/1.-De-la-idea-a-la-materia#12-evoluci%C3%B3n-de-las-ideas-y-diagrama-de-flujo)  
- 1.3. [Implementación de las ideas en el código. Versión alfa.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/1.-De-la-idea-a-la-materia#13-implementaci%C3%B3n-de-las-ideas-en-el-c%C3%B3digo-versi%C3%B3n-alfa)
- 1.4. [Versión beta y progreso del proyecto.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/1.-De-la-idea-a-la-materia#14-versi%C3%B3n-beta-y-progreso-del-proyecto)
- 1.5. [La recta final. Entrega completa.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/1.-De-la-idea-a-la-materia#15-la-recta-final-entrega-completa)

### 2. [El Modo de Batalla.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/2.-El-Modo-de-Batalla.)  
- 2.1. [Inspiración y factibilidad.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/2.-El-Modo-de-Batalla.#21-inspiraci%C3%B3n-y-factibilidad)  
- 2.2. [Implementación dentro del proyecto. Una función más.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/2.-El-Modo-de-Batalla.#22-implementaci%C3%B3n-dentro-del-proyecto-una-funci%C3%B3n-m%C3%A1s)  
    - 2.2.1. [Función _modoBatalla_.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/2.-El-Modo-de-Batalla.#221-funci%C3%B3n-modobatalla)  
    - 2.2.2. [Función _calculoDificultad_.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/2.-El-Modo-de-Batalla.#222-funci%C3%B3n-calculodificultad)   
    - 2.2.3. [Ataque y vida. Función _ataque_ e impresión de la barra de vida mediante _imprimeVida_.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/2.-El-Modo-de-Batalla.#223-ataque-y-vida-funci%C3%B3n-ataque-e-impresi%C3%B3n-de-la-barra-de-vida-mediante-imprimevida)  
    - 2.2.4. [Habilidades: funciones _cpuHabilidad_, _printStats_, _efectoHabilidad_ y _printArrows_.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/2.-El-Modo-de-Batalla.#224-habilidades-funciones-cpuhabilidad-printstats-efectohabilidad-y-printarrows)
- 2.3. [Problemas con la aleatoriedad y su solución.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/2.-El-Modo-de-Batalla.#23-problemas-con-la-aleatoriedad-y-su-soluci%C3%B3n)  

### 3. [Modo Principal.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/3.-Jugar)
- 3.1. [Primeros pasos: funciones principales y sus fallos.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/3.-Jugar#31-primeros-pasos-funciones-principales-y-sus-fallos)
- 3.2. [Sinterización del código y su mejora con más funciones.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/3.-Jugar#32-sinterizaci%C3%B3n-del-c%C3%B3digo-y-su-mejora-con-m%C3%A1s-funciones)
- 3.3. [Últimos detalles y resolución de errores.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/3.-Jugar#33-%C3%9Altimos-detalles-y-resoluci%C3%B3n-de-errores)

### 4. [Gráficos, comentarios y programas auxiliares.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/4.-Gr%C3%A1ficos,-comentarios-y-programas-auxiliares.)
- 2.4. [Gráficos y Comentarios.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/4.-Gr%C3%A1ficos,-comentarios-y-programas-auxiliares.#41-gr%C3%A1ficos-y-comentarios)  
- 2.5. [Programas auxiliares necesarios. Instalación y su configuración óptima.](https://github.com/aigora/twIE_2021-proyecto-buque-insignia/wiki/4.-Gr%C3%A1ficos,-comentarios-y-programas-auxiliares.#42-programas-auxiliares-necesarios-instalaci%C3%B3n-y-su-configuraci%C3%B3n-%C3%B3ptima)