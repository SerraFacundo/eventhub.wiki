## Estructura General del Commit
Como lineamiento general para los titulos vamos a usar la siguiente estructura:
```php-template
<tipo>[!]: <título conciso en minúsculas y modo imperativo>
```
donde el tipo debera concordar con el tipo de commit que se este realizando. Por ejemplo:

```makefile
feat: agrega validación de campos obligatorios en el formulario
fix: corrige error de redondeo en el cálculo de impuestos
refactor!: reorganiza estructura de carpetas, cambios incompatibles
docs: actualiza el README con instrucciones de despliegue
```

## Detalles del Commit
Después de la línea de título, se puede agregar una descripción opcional con más contexto. Se separa del título con una línea en blanco:
```php-template
<tipo>: <título>

Descripción extendida que explique el “qué” y el “por qué” del cambio.
Incluir contexto adicional, referencias a tickets o decisiones técnicas relevantes.
```

### Tipos permitidos

Tipo | Descripción
-- | --
feat | Nueva funcionalidad
fix | Corrección de errores
refactor | Cambios que mejoran el código sin alterar su funcionalidad
perf | Mejoras de rendimiento
docs | Cambios en documentación
test | Adición o modificación de pruebas
chore | Tareas de mantenimiento o cambios que no afectan funcionalidad ni tests
style | Cambios de formato, indentación, espacios, sin impacto funcional
ci | Cambios en configuración de integración continua
build | Cambios que afectan el sistema de build o dependencias

## Convenciones Avanzadas
- Uso de !: Cuando el commit introduce un cambio rupturista (breaking change), se debe agregar un ! justo después del tipo:
    ```makefile
    refactor!: elimina soporte para navegadores antiguos
    ```
- Referencias a tareas: Agrega el identificador del ticket o tarea al final del mensaje si aplica:
    ```vbnet
    fix: corrige error en login cuando el campo está vacío (#1234)
    ```
- Commits agrupados: Si es necesario hacer squash de varios commits, asegurarseque el mensaje resultante mantenga esta estructura.

