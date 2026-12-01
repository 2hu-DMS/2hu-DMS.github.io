# SEMANTICA DE VERSIONADO

Que un programa esté en la versión 4.5.3.6.7 significa que utiliza un sistema de versionado semántico (frecuentemente llamado SemVer), donde cada número separado por un punto indica un nivel diferente de cambios, mejoras o correcciones en el software.
Siguiendo el estándar MAYOR.MENOR.PARCHE (Major.Minor.Patch), cada dígito representa lo siguiente:

- Para un programa en la version 4.5.3.6.7:

1. El primer número (4 - Versión Mayor): Indica la versión principal del programa. Cambia cuando se realizan modificaciones a gran escala (en el diseño, la estructura o la interfaz de programación/API) que no son compatibles con las versiones anteriores. El 4 significa que el software ha tenido cuatro grandes evoluciones o saltos estructurales desde su creación.

## UNMAP - VESION 1.0
### index.html / Sección de entrada - Botón "Entrar"
- En teléfonos móviles esta entrada es funcional y está bien estructurada, posee una imagen de fondo con el diseño inicial de árboles y el edificio Histórico.
En computadoras la imagen se ve pixelada y no se ve en su totalidad pero la sección sigue siendo funcional.

### inicio.html / Sección principal con logo, botones, tarjetas, acceso al mapa
- En teléfonos móviles y en computadoras esta sección es funcional sin mayores errores y sin cambios importantes en el futuro cercano. Los botones redireccionan a los archivos correctos, las tarjetas generan rutas dependiendo de donde se realiza la consulta, sus flechas fucionan. El modo emergencia, sin embargo, todavía no cambia los colores de la intefaz a rojo.

### edificios.html / Sección de botones para acceder a rutas de edificios
- Los botones de esta sección funcionan y por el momento están disponibles rutas hacia el edificio Histórico, el DARACT I y el DARACT II.

### aulas.html / Sección de botones para acceder a rutas de aulas
- Los botones en acordeones de esta sección generan correctamente las rutas a las aulas disponibles PERO HAY ALTAS PROBABILIDADES DE QUE LAS RUTAS DESAPAREZCAN SI EL USUARIO SE SALE DE LA ZONA CORRESPONDIENTE O PODRÍAN CAMBIARSE POR OTRAS RUTAS.

2. El segundo número (5 - Versión Menor): Indica que se han añadido nuevas funcionalidades o características al programa, pero de forma compatible con la versión 4. El 5 nos dice que, dentro de la cuarta versión mayor, este es el quinto paquete acumulado de funciones nuevas.

3. El tercer número (3 - Versión Parche o Patch): Indica correcciones de errores (bug fixes), mejoras de seguridad o ajustes menores que no cambian cómo funciona el programa en esencia. El 6 significa que se han lanzado seis rondas de correcciones o pequeños ajustes sobre la base de la versión 4.5.

4. 6 (Mantenimiento o Compilación / Build/Maintenance): Representa el número de compilaciones o paquetes de actualización intermedios (6) lanzados para optimizar o ajustar la base de ese ciclo.

5. 7 (Hotfix / Rama / ID de Commit): Una corrección de emergencia ultra-específica (lanzada de inmediato para arreglar un fallo crítico) o un identificador interno de la línea de desarrollo.

