# Herramientas y Mantenimiento · Grupo Aztlán

Aplicación móvil con dos módulos independientes. Inicio de sesión con Microsoft 365; los datos se guardan en un libro de Excel en SharePoint.

- **Herramientas:** vales firmados de alta y baja, surtido por entregas, faltantes por obra, reparación y bajas definitivas, requerimientos a Compras y catálogo.
- **Mantenimiento:** unidades, servicios, preventivos, combustible, gastos y reportes de falla.

Cada módulo tiene su menú y su lista de usuarios (`HER_Usuarios` y `VEH_Usuarios`). Vínculos directos: `index.html?modulo=herramientas` e `index.html?modulo=mantenimiento`.

## Versión 3.5.0
- Vales de taller para TALLER 1, 2 y 3, separados de los de obra: folio `VT-`/`ST-`, encargado del taller, firmas y PDF propios. Descuentan del mismo almacén y admiten surtido parcial y retorno.
- Se guardan en las mismas tablas (columna `Obra` con el nombre del taller), por lo que los registros anteriores de esos talleres se reconocen sin modificarlos.
- Vales, faltantes y tablero de consumo permiten ver obras, talleres o ambos. La existencia disponible ahora se llama «en almacén».

## Versión 3.4.0
- Tablero de consumo: gráfico de pastel con el porcentaje de cada consumible (7 principales y «Otros»), en pantalla, PDF y Excel. Se calcula sobre unidades consumidas; no incluye artículos con consumo neto negativo.

## Versión 3.3.0
- Mantenimiento: una cuenta compartida puede tener subusuarios, cada uno con contraseña y rol propios (Usuarios de Mantenimiento > cuenta > Subusuarios). Los administradores entran sin subusuario.
- Contraseña temporal de un solo uso visible, cambio obligatorio en el primer acceso, espera tras 5 intentos y cierre a los 10 minutos sin uso.
- Tablas nuevas, creadas en el primer acceso: `VEH_Subusuarios` (guarda solo la huella PBKDF2 con sal) y `VEH_Bitacora` (quién hizo cada movimiento de Mantenimiento).
- Alcance: la verificación ocurre en el navegador y la cuenta compartida conserva acceso al archivo de Excel. Identifica a las personas; no equivale a cuentas individuales de Microsoft 365.

## Versión 3.2.2
- El tablero abre con todos los consumibles del catálogo (incluida la tornillería) y se filtra desde la lista completa, con búsqueda y selección de uno o varios. El PDF y el Excel respetan la selección.
- Se retiran los botones de ejemplo y la sección Herramientas del tablero.

## Versión 3.2.1
- El administrador de Herramientas ve el tablero de consumo por su cargo, sin necesidad de marcarse. Los demás roles necesitan la marca «gerencial».

## Versión 3.2.0
- Tablero de consumo en Herramientas: por mes, obra, artículo y, cuando haya dos años de registros, comparativo anual. Se descarga en PDF y Excel.
- Lo ven los usuarios marcados como «gerencial» en Usuarios de Herramientas (columna `Gerencial` de `HER_Usuarios`, se crea al primer acceso).
- Consumo = salidas a obra − retornos a taller. No incluye el material libre de los vales.

## Versión 3.1.0
- El vale se divide en Consumibles, Herramientas y Material al capturarlo, consultarlo e imprimirlo.
- Material es texto libre: queda en el vale, sin existencias ni movimientos de stock.
- Catálogo > Clasificación define si un artículo es consumible o herramienta (columna `Grupo` de `HER_Materiales`, se crea al primer acceso). La tornillería del catálogo aparece como consumible y conserva sus existencias.

## Versión 3.0.0
- Un vale interrumpido por falla de conexión ya no se duplica al reenviarse.
- Una solicitud no puede surtirse dos veces; los surtidos parciales se completan desde el mismo vale.
- No se permiten salidas mayores a la existencia en taller.
- La herramienta dañada o incompleta pasa a «En reparación»; la baja definitiva la autoriza el administrador.
- Requerimientos a Compras con alerta en la aplicación y correo (Microsoft Graph, `Mail.Send`).
- Al primer acceso se crean en el libro las tablas `VEH_Usuarios`, `HER_Requerimientos` y `HER_Config`, y las columnas `Entregas` y `Usuario`. Respalde el libro antes de publicar.

Los permisos por rol se validan en la aplicación. La protección de los datos depende de los permisos del archivo en SharePoint.
