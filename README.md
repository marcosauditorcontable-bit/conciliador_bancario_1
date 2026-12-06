# Manual de Usuario e Instructivo de Instalación
**MASGcontable — Conciliador Bancario Automatizado**
Versión 1.0 | Documento para clientes
---
## 1. Introducción
Bienvenido a **MASGcontable**, su herramienta de escritorio para conciliar
automáticamente el libro auxiliar de bancos contra los estados de cuenta del banco.
La aplicación le permite:
- Cruzar transacciones de contabilidad y banco por fecha, monto y referencia.
- Identificar transacciones cuadradas, en tránsito, comisiones bancarias y diferencias.
- Exportar un reporte de conciliación en Excel.
- Guardar sus configuraciones de columnas para uso futuro.
---
## 2. Paso 1: Instalación y Primera Ejecución
1. Recibirá un archivo comprimido `.zip` con el ejecutable `conciliador_bancario_1.exe`.
2. Descomprima el contenido en la carpeta de su preferencia (por ejemplo,
`C:\Contable`).
3. Haga doble clic en `conciliador_bancario_1.exe` para iniciar la aplicación.
4. La primera ejecución puede tardar entre 5 y 15 segundos mientras el programa se
prepara. Esto es normal.
> **Nota:** Si Windows muestra el aviso *"Windows protegió su PC"*, haga clic en
**"Más información"** y luego en **"Ejecutar de todas formas"**. Esto ocurre porque el
ejecutable no tiene firma digital de una autoridad certificada.
---
## 3. Paso 2: Activación de Licencia por HWID
La aplicación está protegida por licencia. Solo necesita activarla **una vez** por
computadora.
### 3.1 Obtener su código de hardware (HWID)
1. Al abrir la aplicación por primera vez, aparecerá la ventana **"Activación —
MASGcontable"**.
2. En esa ventana verá su **HWID**, un código único de 16 caracteres que identifica su
computadora.
3. Haga clic en el botón **"Copiar HWID completo"** para copiarlo al portapapeles.
4. Envíe ese código al proveedor (por WhatsApp, correo electrónico o el medio
acordado).
### 3.2 Recibir y aplicar la licencia
1. El proveedor generará un archivo de licencia con extensión **`.lic`** y se lo enviará.
2. Guarde ese archivo en su computadora (por ejemplo, en la misma carpeta del
programa).
3. En la ventana de activación, haga clic en **"Examinar..."** y seleccione el archivo `.lic`
recibido.
4. Haga clic en **"Activar"**.
5. Si la licencia es válida, verá el mensaje *"¡Licencia válida!"* y la aplicación principal se
abrirá automáticamente.
> **Importante:** La licencia queda guardada en su equipo. No necesitará repetir este
proceso a menos que cambie de computadora o reinstale Windows.
---
## 4. Paso 3: Primeros Pasos y Uso Diario
### 4.1 Conciliar sus cuentas
1. En la pantalla principal, seleccione el **Excel de contabilidad** (su libro auxiliar de
bancos) con el botón **"Examinar..."**.
2. Seleccione el **estado de cuenta del banco** (archivo Excel o TXT) en el segundo
campo.
3. Si sus archivos tienen nombres de columnas poco comunes, use el botón **"Mapear
columnas"** para indicar manualmente qué columna corresponde a cada dato (fecha,
descripción, débito, crédito, etc.). Puede guardar el mapeo como perfil para la próxima
vez.
4. Presione el botón **"Conciliar"**.
### 4.2 Revisar los resultados
La aplicación clasifica cada transacción en pestañas:
- **Cuadradas:** coinciden en contabilidad y banco. No requieren acción.
- **En Tránsito:** emitidas en contabilidad pero aún no reflejadas en el banco.
- **Comisiones:** débitos bancarios no registrados en contabilidad.
- **Dif. Contabilidad:** registros de contabilidad sin contraparte en el banco.
- **Dif. Banco:** movimientos del banco sin registro contable.
Debajo del resumen encontrará **acciones contables recomendadas** para cada
categoría.
### 4.3 Exportar el reporte
1. Presione el botón **"Exportar reporte"**.
2. Elija la ubicación y nombre del archivo.
3. Se generará un libro de Excel con una hoja por cada categoría de resultado.
### 4.4 Base de datos local
La aplicación guarda automáticamente su historial de conciliaciones y configuraciones
en una base de datos SQLite local, ubicada en:
```
%APPDATA%\MASGcontable\conciliador.db
```
Esta base se crea sola en la primera ejecución. No necesita instalar ni configurar nada
adicional.
## 5. Aviso de Respaldo Importante
> ** ADVERTENCIA CRÍTICA**
>
> La base de datos local (`conciliador.db`) y el archivo de licencia (`licencia.lic`) se
encuentran en la carpeta `%APPDATA%\MASGcontable\` de su usuario de Windows.
>
> - **Nunca elimine, mueva ni renombre** la carpeta `MASGcontable` sin antes realizar
una copia de seguridad.
> - Si borra la base de datos, **perderá el historial de conciliaciones** y las
configuraciones de columnas guardadas.
> - Si borra el archivo de licencia, la aplicación le pedirá activarse nuevamente (aunque
puede volver a cargar el mismo archivo `.lic`).
> - Se recomienda incluir la carpeta `%APPDATA%\MASGcontable\` en sus respaldos
periódicos.
---
## Soporte
Para consultas, renovaciones de licencia o problemas técnicos, contacte al proveedor de
la aplicación.
