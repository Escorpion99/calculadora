##Explicación de la Creación y Manejo de Ramas

Las ramas en Git nos permiten trabajar en nuevas funcionalidades, errores o experimentos de forma independiente de la rama principal. Esto es esencial para un desarrollo ordenado y para evitar que cambios inestables lleguen al código principal.

Crear una rama: Para empezar a trabajar en una nueva funcionalidad (por ejemplo, la operación de suma), creas una nueva rama a partir de tu rama principal.

Comando: git checkout -b feature/nombre-de-la-funcion

Ejemplo: git checkout -b feature/opcion-menu-operacion-suma

Cambiar de rama: Para moverte entre ramas y trabajar en diferentes tareas.

Comando: git checkout nombre-de-la-rama

Ejemplo: git checkout develop

##Ejemplos de Comandos de Fusión de Ramas

La fusión (merge) es el proceso de combinar los cambios de una rama en otra; Git merge <nombre-de-la-rama> realiza una fusión "fast-forward" (avance rápido) si el historial lo permite. En este tipo de fusión, Git simplemente actualiza la rama actual con los cambios de la otra, lo que puede sobrescribir archivos en lugar de combinar el código.

##Proceso Paso a Paso de Sincronización Local con Remoto

Mantener tu repositorio local y el remoto sincronizados es vital para trabajar en equipo y mantener un historial de cambios actualizado.

Traer los cambios del repositorio remoto:

Comando: git pull origin <nombre-de-la-rama-remota>

Ejemplo: git pull origin develop

Propósito: Descarga los últimos cambios del servidor y los fusiona en tu rama local. Es una buena práctica hacerlo antes de empezar a trabajar.

Subir tus cambios al repositorio remoto:

Comando: git push origin <nombre-de-la-rama-local>

Ejemplo: git push origin develop

Propósito: Envía tus commits locales al servidor, haciendo que tus cambios estén disponibles para los demás.

##Retos Enfrentados y Aprendizajes Clave

Durante esta actividad, se enfrentaron varios retos comunes en el desarrollo con Git:

Problema: La fusión de ramas sobrescribía los archivos en lugar de combinarlos, resultando en la pérdida del código de las operaciones anteriores.

Solución: Se identificó que la causa era el comportamiento por defecto de "fast-forward" de Git. La solución fue usar git merge --no-ff, que fuerza una fusión con un commit para combinar los archivos correctamente.