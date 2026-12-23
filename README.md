# ContaNube
Sistema contable web desarrollado con JavaScript y Firebase.
# ContaNube: sistema contable web en la nube

Aplicación web para pequeños negocios que reúne inventario, facturación, gastos y deudas en un solo lugar, desde el computador o el celular.

Autor: Avelino Sogamoso 
Desarrollo: proyecto propio, construido con apoyo de inteligencia artificial (Claude).

# Problema que resuelve

Llevar inventario, ventas y gastos por separado dificulta saber qué hay, qué se debe y qué falta por cobrar. ContaNube centraliza esa información y la sincroniza entre dispositivos.

# Funcionalidades
- Inventario en 4 bodegas, con traslados entre ellas
- Facturas de venta que descuentan el inventario automáticamente
- Ventas de contado o a crédito, con fechas de crédito y de pago
- Descarga de facturas en PDF y Excel
- Gastos, proveedores y préstamos
- Importación y exportación desde Excel o CSV
- Dashboard con gráficas y estado de resultados
- Avisos de productos agotados y recordatorios diarios
- Análisis del negocio con IA (requiere configurar Firebase AI Logic y App Check)

# Roles
Rol	Acceso
Administrador	Todo el sistema y autorización de usuarios
Vendedor	Facturas, productos uno por uno y traslados

Las cuentas nuevas requieren autorización de un administrador.

# Tecnologías

HTML, CSS, JavaScript, Firebase (Authentication, Firestore, Hosting, AI Logic, App Check), Chart.js, SheetJS y jsPDF.

# Instalación
Crear un proyecto en Firebase y activar Authentication (correo y contraseña) y Firestore.
Pegar la configuración del proyecto en index.html.
Publicar las reglas de firestore.rules.
Ejecutar firebase deploy --only hosting.
Registrar el primer usuario y, en la colección usuarios, asignarle role: admin y estado: activo.
Para la IA: activar AI Logic y App Check, y pegar la clave de reCAPTCHA en index.html.
Limitaciones y mejoras futuras
Un vendedor autorizado podría modificar datos de productos con herramientas técnicas.
El descuento de inventario no usa transacciones, por lo que dos ventas simultáneas podrían descuadrar el stock.
Los recordatorios solo se ven con la aplicación abierta.
No registra conteos físicos ni arqueos de caja.
