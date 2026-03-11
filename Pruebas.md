Reporte de Aseguramiento de Calidad (QA)
A continuación, se detalla el estado de las validaciones realizadas sobre el módulo de nómina y acceso, correspondientes al ciclo de pruebas actual.

Registro de Actividades**_
* Número de prueba: 01

Identificador: QA-01

Área funcional: Gestión de acceso

Contexto: Se busca validar que el flujo de autenticación permita el ingreso de usuarios con credenciales correctas sin presentar bloqueos.

Procedimiento: después de cargar la interfaz de entrada, se suministraron las credenciales de usuario y clave de acceso, procediendo con la ejecución del comando de inicio.

Expectativa: El sistema debe validar la identidad, otorgar el acceso y redirigir automáticamente al tablero de control principal de.

Estado final: El ingreso se realizó de forma fluida y el panel principal cargó sin inconvenientes.

* Número de prueba: 02

Identificador: QA-02

Área funcional: generación de comprobantes

Procedimiento: Una vez dentro del entorno, se procedió a ubicar al empleado dentro de la base de datos para cargar sus registros del salario que actualmente tiene y proceder con la emisión del documento de pago.

Expectativa: La plataforma debe procesar la información de nómina y proyectar un documento digital que refleje fielmente los valores ingresados.

Estado final: El sistema procesó la información de manera íntegra y el comprobante fue generado conforme a los parámetros establecidos.

* Número de prueba: 03

Identificador: QA-03

Área funcional: Historial y consultas

Procedimiento: Se navegó hasta la sección de archivos de pago para realizar una búsqueda filtrada, definiendo un rango de fechas específico para localizar registros previos.

Expectativa: La interfaz debe filtrar y listar exclusivamente los documentos que coincidan con el periodo de tiempo solicitado por el usuario.

Estado final: La consulta devolvió los registros exactos, permitiendo una visualización clara de los periodos seleccionados.

* Número de prueba: 04

Identificador: QA-04

Área funcional: Gestión de archivos

Procedimiento: Tras localizar el documento requerido en la lista, se activó la instrucción de descarga local para verificar la integridad del archivo resultante.

Expectativa: El sistema debe empaquetar la información en un archivo con extensión PDF y guardarlo en el equipo local.

Estado final: El archivo fue transferido exitosamente y el formato PDF es legible y correcto.

* Número de prueba: 05

Identificador: QA-05

Área funcional: Edición de registros existentes

Contexto: Se requiere comprobar que el sistema permita realizar ajustes sobre documentos ya generados en caso de errores en la captura de datos.

Procedimiento: Se seleccionó un registro de pago previo y se activó el modo de edición para modificar valores específicos de las deducciones, guardando posteriormente los cambios.

Expectativa: La plataforma debe actualizar la base de datos en tiempo real y reflejar los nuevos montos en la previsualización del documento.

Estado final: Las modificaciones se aplicaron correctamente y el sistema guardó el historial de cambios sin errores.

* Número de prueba: 06

Identificador: QA-06

Área funcional: Gestión de almacenamiento y archivo

Contexto: El objetivo es validar la capacidad de organizar el repositorio, moviendo documentos activos a un estado de consulta histórica.

Procedimiento: Tras ubicar el lote de comprobantes del mes anterior, se ejecutó la instrucción para enviarlos al archivo digital, liberando así la vista principal de nómina.

Expectativa: Los documentos deben dejar de aparecer en la lista de gestión inmediata, pero permanecer disponibles y legibles en el módulo de historial.

Estado final: El proceso de archivado se completó con éxito; los registros se trasladaron a la sección correspondiente de manera íntegra.

* Número de prueba: 07

Identificador: QA-07

Área funcional: Depuración de datos

Contexto: Evaluar la funcionalidad de eliminación para descartar registros creados por error o duplicados.

Procedimiento: Se identificó una entrada de prueba redundante y se procedió a solicitar su borrado definitivo del sistema de gestión.

Expectativa: El sistema debe solicitar una confirmación de seguridad y, tras la aprobación, remover el registro permanentemente de la vista y de los cálculos totales.

Estado final: El elemento fue removido satisfactoriamente y la coherencia de los datos restantes no se vio afectada.