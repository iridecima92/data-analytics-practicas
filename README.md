# Proyecto Data Analytics – Coderhouse

## Descripción

Repositorio destinado a almacenar las prácticas y entregas realizadas durante la formación en Data Analytics de Coderhouse.

## Preentrega 3 – SQL Server: Base de datos TechStore

### Objetivo

Crear y poblar una base de datos relacional para una cadena de tecnología llamada TechStore, utilizando Microsoft SQL Server.

### Modelo de datos

La base de datos `Ventas_Tech_DB` está compuesta por cuatro tablas:

- **categorias:** almacena las categorías de los productos.
- **clientes:** contiene la información de los clientes.
- **productos:** registra los productos, sus precios, stock y categorías.
- **ventas:** almacena las operaciones de venta, relacionando clientes y productos.

### Relaciones

- Categorías → Productos (1:N).
- Clientes → Ventas (1:N).
- Productos → Ventas (1:N).

### Contenido del script

El archivo `ventas_tech_db.sql` incluye cuatro secciones:

1. **DROP TABLES:** eliminación de tablas existentes.
2. **CREATE TABLES:** creación de las cuatro tablas y definición de claves primarias y foráneas.
3. **INSERT DATA:** carga de 25 registros de ejemplo.
4. **VALIDACIÓN:** consultas SELECT para verificar los datos ingresados.

### Cómo ejecutar

1. Abrir SQL Server Management Studio (SSMS).
2. Abrir el archivo `ventas_tech_db.sql`.
3. Ejecutar el script completo con F5.
4. Verificar que las consultas finales devuelvan:
   - 4 categorías.
   - 5 clientes.
   - 6 productos.
   - 10 ventas.

### Herramientas utilizadas

- Microsoft SQL Server.
- SQL Server Management Studio (SSMS).
- GitHub.
