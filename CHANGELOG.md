# Historial de cambios

## v2.2.0

Nueva subpestaña **Pruebas** en Sistema (pruebas de estrés y diagnóstico con informe para el cliente), integración opcional con Sylred Antivirus y mejoras en la desinstalación y la limpieza.

**Seguridad**
- Módulo común de seguridad: punto de restauración verificado (`New-WinTallerRestorePoint`), copia de claves del registro antes de borrarlas y cuarentena en `C:\ProgramData\WinTaller\cuarentena` (carpetas, archivos y claves) con restauración a su ruta original. Nunca se mueven ni borran rutas o claves protegidas del sistema.
- Desinstalar: crea un punto de restauración antes de empezar y pide confirmación si no se puede verificar.

**Novedades**
- **Pantalla de carga** al abrir WinTaller: logo, versión, lo que se está preparando en cada momento (pestaña por pestaña) y una barra de progreso, mientras se crea la ventana. Va en su propio hilo, así que se mueve aunque el programa esté ocupado, y se cierra sola al aparecer la ventana principal.
- Sistema: nueva subpestaña **Pruebas** (estrés y diagnóstico), programada desde cero para WinTaller. **Prueba de procesador** en modo ligero, normal o máximo, de 1 a 240 minutos. Cada cálculo (coma flotante, enteros y vectorial SIMD si está disponible) se compara con un resultado de referencia y cualquier diferencia se cuenta como error de cálculo. En vivo: uso y frecuencia de la CPU, temperatura, RAM, cálculos verificados, errores, tiempo restante y gráfica de carga y temperatura. Pide confirmación antes de empezar, no arranca con batería salvo confirmación expresa, se para al instante con **Detener** (hilos de prioridad baja) y se detiene sola si la CPU llega al límite de temperatura (95 °C por defecto). La temperatura sin drivers es orientativa y solo está en algunas placas; si no está, se avisa. No cambia nada del sistema.
- Pruebas: **prueba de memoria RAM**. Reserva el porcentaje elegido de la memoria libre (70 % por defecto, dejando siempre al menos 1 GB libre para Windows) y la recorre con 8 patrones de escritura y verificación (ceros, unos, 0xAA/0x55 alternos, bit desplazado a 1 y a 0, aleatorio con semilla y dirección propia). Cada error se anota con su patrón, posición, valor esperado y leído. La memoria se libera siempre al terminar, al detenerla o si falla. Avisa de que, desde Windows, no sustituye a una prueba de memoria desde el arranque.
- Pruebas: se pueden marcar varias pruebas (procesador y memoria) y se hacen una detrás de otra, con el tiempo total en la confirmación, el tiempo restante de toda la serie y un resumen final. **Detener** para la prueba en curso y no empieza las siguientes. La memoria libre se lee en segundo plano al abrir la pestaña.
- Pruebas: detecta la temperatura de CPU **fija** que dan muchas placas por ACPI (no cambia ni medio grado con el procesador cargado), lo avisa en el registro y la marca como no fiable en el resumen. Una vez detectada, se recuerda mientras WinTaller siga abierto y vale también para las pruebas de memoria y disco.
- Pruebas: **prueba de disco** sin la caché de Windows: escritura y lectura secuencial (bloques de 1 MB) y aleatoria de 4 KB con 1 y 8 hilos, en MB/s e IOPS. Cada lectura se verifica contra lo escrito (cada bloque de 4 KB lleva su propia posición). Comprueba antes el espacio libre (archivo y 1 GB de margen). El archivo temporal se abre con «borrar al cerrar», así que desaparece aunque la prueba se detenga, falle o se cierre el programa; no se usa una carpeta que sea un enlace. Muestra la salud SMART de los discos (estado, temperatura, horas, desgaste y errores) y lee la temperatura del disco cada 15 s, con parada automática a 70 °C (configurable).
- Pruebas: revisión de **estabilidad del sistema** al terminar. Lee el Visor de eventos de los días elegidos (30 por defecto) y del tiempo de las pruebas: errores de hardware WHEA, pantallazos azules (con su código), Kernel-Power 41 (grave si trae código de pantallazo, aunque no exista el evento 1001), apagados inesperados (6008) y errores de disco (disk, Ntfs, stornvme, storahci, iaStor). Los clasifica como graves o avisos y dice cuántos han ocurrido durante las pruebas. Mientras duran las pruebas se **vigilan en directo los errores WHEA**: un error de hardware las detiene todas. Tras una parada automática se sigue haciendo la revisión del Visor de eventos.
- Pruebas: **prueba combinada** de procesador y memoria a la vez (la que más carga la fuente y la refrigeración). Si una de las dos partes se detiene o falla, se detiene la otra; los errores indican si son de CPU o de RAM.
- Pruebas: **perfiles** Rápido (unos 10 min), Completo (unos 45 min) y Personalizado, con la duración total aproximada. Al cambiar cualquier opción, el perfil pasa a Personalizado.
- Pruebas: **informe para el cliente**. Se crea solo al terminar, en `Documentos\WinTaller\Informes\Pruebas-<EQUIPO>-<fecha>.html`, con el estilo del informe del equipo. Incluye: veredicto **APTO / CON AVISOS / NO APTO** con sus motivos, datos del equipo, resumen y detalle de cada prueba, temperaturas con gráfica SVG, SMART, eventos y errores WHEA. Botones **Abrir informe** e **Imprimir / PDF**. El veredicto aparece también en el registro.
- Pruebas: la temperatura fija de CPU (valor ACPI que no es real) deja de dibujarse en la gráfica en cuanto se detecta.
- Informes: el estilo de los informes HTML está ahora en un solo sitio y lo comparten el informe del equipo y el de las pruebas (el informe del equipo no cambia).
- Pruebas: **sensores avanzados** opcionales (botón **Activar sensores**). Descarga de GitHub LibreHardwareMonitorLib 0.9.6 y, si no está, el driver PawnIO 2.2.0, con versión y SHA-256 fijados (y firma digital en PawnIO). Con ellos las pruebas leen la temperatura real de la CPU, su consumo y la temperatura de la gráfica, y la parada automática por temperatura funciona en cualquier equipo. Al terminar las pruebas ofrece desinstalar PawnIO si lo instaló WinTaller (y lo recuerda al cerrar); botón **Quitar driver PawnIO**. WinTaller no incluye ninguna de las dos piezas.
- `-SelfTest` compila el motor de pruebas, hace 2 s de CPU, 128 MB de RAM y 64 MB de disco sin errores, comprueba el monitor, el cálculo de memoria a probar, que la memoria se libera, que el archivo temporal del disco se borra, la clasificación de los eventos, que un error WHEA simulado detiene la prueba, la prueba combinada (y que al parar una parte se para la otra), la duración de los perfiles, los veredictos de ejemplo, un informe HTML de prueba y que las descargas de los sensores están fijadas con su SHA-256, y verifica que los errores introducidos a propósito se detectan. Si algo falla, termina con código 1.
- Cartel de carga: al entrar por primera vez en Desinstalar, Rendimiento, Drivers, Seguridad, Inicio, Puertos y Privacidad (y al cargar los servicios al arrancar) se muestra qué está haciendo el programa mientras lee los datos, en lugar de parecer colgado. El tiempo de carga de cada subpestaña se anota en `diagnostico.log`.
- Protección: nueva subpestaña **Antivirus** para **Sylred Antivirus** (ClamAV), opcional. WinTaller no incluye ni instala ningún motor: si Sylred está instalado, muestra el estado de su servicio (protección, motor, firmas, amenazas, residente, último análisis), lanza análisis rápido, completo o de una carpeta, actualiza firmas, detiene el análisis y pone amenazas en cuarentena a través de su tubería local `\\.\pipe\SylredAV`. El estado se refresca cada 2,5 s solo mientras la subpestaña está a la vista, siempre en segundo plano. Restaurar, eliminar, ignorar y los ajustes se hacen en la interfaz de Sylred. Si no está instalado, ofrece descargarlo desde su publicación oficial en GitHub, comprueba el SHA-256 y abre su instalador normal; si el servicio está detenido, permite iniciarlo. No toca Microsoft Defender ni escribe nada en el registro o las carpetas de Sylred.
- `Iniciar.bat` abre WinTaller sin la ventana negra de la consola (y al reiniciar como administrador tampoco aparece). Para ver la consola, sigue estando `Diagnostico.bat`.
- Desinstalar: al terminar, busca los restos de cada programa desinstalado (carpeta de instalación, carpetas con su nombre o el del fabricante en Program Files, ProgramData y AppData, accesos directos rotos y claves en `HKLM\SOFTWARE`, `WOW6432Node` y `HKCU\Software`). Solo coincidencias exactas de nombre, nunca algo que use otro programa instalado. Los de confianza alta vienen marcados; lo que se quita va a la cuarentena.
- Desinstalar: botón **Cuarentena** para ver, restaurar o borrar definitivamente lo que se ha quitado.
- Optimización: botón **Carpetas vacías**. Busca carpetas sin ningún archivo en Program Files, ProgramData y AppData de programas que ya no están instalados (no entra en carpetas de Windows, Microsoft ni fabricantes de hardware, no sigue enlaces y no toca nada cambiado en los últimos 7 días). Lo que se quita va a la cuarentena.
- Windows más ágil: segundos en el reloj, archivos ocultos visibles, "Hibernar" en el menú de apagado, quitar la búsqueda web del menú Inicio y sudo para Windows (11 24H2). Todas con **Deshacer**.
- Energía: plan **Máximo rendimiento** (se crea la copia del plan oculto si no existe).
- Limpieza: **Limpiar cache de navegadores** detecta los navegadores instalados (Chrome, Edge, Brave, Vivaldi, Opera, Opera GX y Firefox). Si alguno está abierto, avisa y ofrece cerrarlo (primero de forma normal y, si no responde, forzando el cierre) o limpiar solo los cerrados. Borra también las cachés de sombreadores y GPU, e informa de lo liberado por navegador. Nunca toca historial, contraseñas, cookies ni pestañas.
- Instalar: nueva categoría **IA** con ChatGPT (desde la Microsoft Store), Claude, OpenCode y OpenCode CLI. El instalador admite paquetes del origen `msstore`.

**Correcciones**
- Windows más ágil y demás ajustes del equipo: la columna "Recomendado" pone "Ya aplicado" cuando el ajuste ya está activo, y "Aplicar marcados" se salta los que ya están aplicados (lo anota en el registro) en lugar de volver a escribirlos.
- Desinstalar: se espera a los procesos hijo del desinstalador (NSIS, Inno Setup…). Antes, los que se copian a TEMP y salen enseguida se daban por terminados mientras seguían trabajando. Al detener la cola también se cierran esos procesos.

## v2.1.2

Segunda tanda de correcciones de la auditoría de seguridad.

**Seguridad**
- Copias: aviso cuando la unidad de destino no está cifrada con BitLocker.
- Los desinstaladores que se ejecutan mediante `cmd.exe /c` muestran el comando y piden confirmación con permisos de administrador.
- Fallos que antes se ignoraban al cambiar el sistema ahora se avisan o se anotan: límite de puntos de restauración, arranque de Windows Update y de la Optimización de entrega, tareas programadas al revertir, restablecimiento de red y cambios de la pestaña Privacidad.

**Proyecto**
- `SECURITY.md`: cómo avisar de una vulnerabilidad en privado y cómo se publica cada versión.
- Análisis automático en GitHub Actions en cada cambio: sintaxis en PowerShell 5.1, PSScriptAnalyzer y autocomprobación `-SelfTest`.

## v2.1.1

Correcciones de la auditoría de seguridad (ISO/IEC 27001 / 27002).

**Seguridad**
- Las páginas web y los informes se abren con la sesión normal del usuario: el navegador ya no arranca con permisos de administrador.
- El instalador de TinyWall solo se ejecuta si lo firma su autor (Károly Dávid Pados), no basta con cualquier firma válida.
- Las herramientas de Windows se ejecutan por su ruta completa en `System32`, también en `Iniciar.bat` y `Diagnostico.bat`. Los desinstaladores que indican un programa sin ruta (`rundll32.exe`…) se buscan en `System32`.
- Aviso al arrancar si el programa se eleva con la cuenta de otro administrador: los ajustes de usuario irían a esa cuenta.

**Mejoras**
- `diagnostico.log` se renueva al pasar de 1 MB (se conserva el anterior como `diagnostico.anterior.log`).
- El informe de batería lleva la fecha en el nombre y ya no sobrescribe el anterior.
- El informe del equipo indica que contiene datos confidenciales.

## v2.1.0

**Novedades**
- **Protección › Puertos:** escáner de los puertos a la escucha, con el programa que los abre, sus servicios y su firma digital. Indica si el cortafuegos de Windows deja entrar conexiones para el perfil de red activo y valora cada puerto. Permite bloquear un puerto con una regla propia (grupo *WinTaller*) y quitar el bloqueo. Si hay otro cortafuegos que filtra por su cuenta (TinyWall), lo detecta y lo indica.
- **Protección › Privacidad:** busca la telemetría de Windows (servicios, tareas programadas y ajustes) y de los programas instalados (Office, Edge, Firefox, Visual Studio, SDK de .NET, PowerShell 7, NVIDIA, Intel, HP, Dell), además de servicios y tareas de otros programas cuyo nombre indica telemetría. Cada elemento se desactiva y se vuelve a activar desde la pestaña.
- **Rendimiento › Windows más ágil:** «Finalizar tarea» en la barra de tareas, menú contextual clásico, extensiones de archivo, Explorador en «Este equipo», historial del portapapeles, rutas largas, cierre de programas colgados al apagar y mensajes detallados de arranque. Botón **Deshacer** para volver al valor de Windows.

**Seguridad**
- Las herramientas nuevas llaman a `sc.exe` y `netstat.exe` por su ruta completa.
- El tipo de inicio original de los servicios desactivados se guarda en la carpeta protegida (`C:\ProgramData\WinTaller\privacidad.json`).
- Los servicios críticos tampoco se pueden desactivar desde Privacidad.

## v2.0.0

Primera versión pública. El programa pasa a llamarse **WinTaller** (antes «Optimizar Windows») y estrena icono.

**Nueva organización:** 4 pestañas principales con subpestañas: Sistema (Servicios, Inicio, Drivers), Optimización (Limpieza y mantenimiento, Rendimiento), Programas (Instalar, Desinstalar) y Protección (Seguridad, Copias).

**Novedades**
- **Inicio:** programas que arrancan con Windows, con su firma digital. Se pueden deshabilitar y volver a habilitar (igual que en el Administrador de tareas), abrir su ubicación o analizarlos con Microsoft Defender.
- **Seguridad:** revisión del equipo (antivirus, firewall, UAC, SMBv1, BitLocker, arranque seguro, actualizaciones, cuentas e inicio) y análisis con Microsoft Defender: rápido, completo, de una carpeta o USB y sin conexión. Lista de amenazas detectadas.
- **Rendimiento** (antes «Equipo»): muestra el estado actual de cada ajuste antes de aplicarlo, marca solo los recomendados que faltan y permite un único plan de energía. Guarda una copia de los ajustes antes de aplicar.
- **Diagnóstico:** salud de discos (SMART), pantallazos azules y apagados inesperados, test de memoria e informe HTML del equipo.

**Seguridad**
- Las limpiezas ya no siguen enlaces de carpeta (junctions).
- Los scripts internos, descargas y copias de ajustes se guardan en una carpeta protegida (`C:\ProgramData\WinTaller`).
- El instalador de TinyWall solo se ejecuta si su firma digital es válida.
- Los desinstaladores registrados solo para el usuario piden confirmación antes de ejecutarse como administrador.
- No se detiene un servicio si algún servicio crítico depende de él.
- winget se ejecuta desde su ruta fija, no desde el PATH.

**Correcciones**
- «Revertir cambios» ya no activa tareas programadas que Windows trae deshabilitadas.
- Búsqueda de drivers por identificador: se evita el aviso «ya no está disponible».
- El límite de un punto de restauración cada 24 h vuelve a su valor después de crear el punto.
- Copias de carpetas más rápidas con muchos archivos.
- Una sola ventana del programa abierta a la vez.
