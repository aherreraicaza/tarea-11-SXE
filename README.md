# tarea 11 SXE

Base de datos usada: real.

## Ejercicio 1 - Dependencias

Al instalar solo Facturación se instalaron estos módulos:

account, account_add_gln, account_edi_proxy_client, account_edi_ubl_cii, account_payment, account_peppol, account_peppol_response, account_qr_code_sepa, analytic, auth_passkey_portal, auth_signup, auth_totp_mail, auth_totp_portal, base_iban, base_install_request, base_vat, certificate, digest, google_gmail, http_routing, iap_mail, l10n_es, l10n_es_edi_facturae, mail, mail_bot, microsoft_outlook, onboarding, partner_autocomplete, payment, phone_validation, portal, privacy_lookup, product, resource, resource_mail, sms, snailmail, snailmail_account, spreadsheet, spreadsheet_account, spreadsheet_dashboard, spreadsheet_dashboard_account, uom.

Luego instalé Contactos, Ventas, Compras e Inventario.

## Ejercicio 2 - Configuración

Datos de la empresa, logo, plan contable PYMEs, IVA 21 %, IBAN en Banco y funciones contables en mi usuario:

![empresa](capturas/empresa_odoo.png)
![ajustes](capturas/ajustes_facturacion_odoo.png)
![banco](capturas/diario_banco_odoo.png)
![funciones contables](capturas/funciones_contables_odoo.png)

## Ejercicio 3 - Importación

Los CSV están en datos/importacion. Orden de carga:
1. 01_etiquetas.csv
2. 02_contactos_empresas.csv
3. 03_personas_contacto.csv
4. 04_categorias_producto.csv
5. 05_productos.csv

Fallos que tuve al importar:
- Faltaban contactos del Excel, rehíce el CSV y volví a importar con IDs.
- A Coruña daba error, cambié el nombre en el CSV.
- Tuve que poner ES delante de los NIF.
- Los impuestos no los cogía por nombre, puse los IDs sacados de Odoo.

A mano: pack KIT-001, recargo a Ferretería O Castro y posición intracomunitaria a Tecnologias do Minho. SV-001 no dejaba pasarlo a horas porque ya estaba en facturas confirmadas.

![contactos](capturas/contactos_odoo.png)
![productos](capturas/productos_odoo.png)
![categoria hardware](capturas/categoria_hardware_odoo.png)
![impuestos producto](capturas/producto_impuestos_odoo.png)
![proveedor producto](capturas/producto_proveedor_odoo.png)

## Ejercicio 4 - Numeración

En la primera factura puse F2026-0101 antes de confirmar y las demás ya salieron solas hasta la F2026-0106.

![facturas emitidas](capturas/facturas_emitidas_odoo.png)

## Ejercicio 5 - Facturas

Antes de meterlas dupliqué la base como real_antes_facturas. Todas confirmadas y sin pagar/cobrar.

[PDF F2026-0101](capturas/factura_F2026-0101.pdf)

![recargo](capturas/factura_recargo_odoo.png)
![intracomunitaria](capturas/factura_intracomunitaria_odoo.png)
![facturas recibidas](capturas/facturas_recibidas_odoo.png)
![retencion](capturas/factura_retencion_odoo.png)

## Ejercicio 6 - Exportación y verificación

Exportaciones en datos/exportacion.

| Modelo | Filas Excel | Registros Odoo | Diferencia |
|---|---|---|---|
| Clientes | 8 | 8 | 0 |
| Proveedores | 5 | 5 | 0 |
| Personas contacto | 12 | 12 | 0 |
| Productos | 14 | 14 | 0 |
| Facturas emitidas | 6 | 6 | 0 |
| Facturas recibidas | 5 | 5 | 0 |

Comprobados a mano: Distribuciones Atlántico, Tecnologias do Minho e Infodistribución Galicia (NIF, dirección y teléfono ok).
Suma facturas emitidas: 9.140,00 € base / 10.507,25 € total (cuadra con el enunciado).
Exportación gestoría: datos/exportacion/gestoria_clientes.csv (solo nombre, NIF y dirección).

## Ejercicio 7 - Módulo adicional

Instalé Proyectos en vez de PdV o Empleados porque ParguelaPlus hace mantenimiento y sirve para llevar tareas de clientes (en Community trae proyectos y tareas). Creé un proyecto para Hotel Ría de Arousa con una tarea de revisión mensual.

## Copia final

Fichero: sxe_tarea11_real_backup.zip
Fecha: 26/11/2026

## Incidencias

| Fecha | Síntoma | Causa | Solución |
|---|---|---|---|
| 26/11/2026 | Faltaban contactos | Faltaban filas al pasar del Excel | Reimportar con IDs |
| 26/11/2026 | Error provincia A Coruña | Texto distinto al de Odoo | Corregir en el CSV |
| 26/11/2026 | Error impuestos | No coincidía el nombre | Usar IDs de Odoo |
| 26/11/2026 | SV-001 no cambia a horas | Ya estaba en facturas confirmadas | Dejado así |

## IA

Herramienta: ChatGPT.
Uso: ayuda con los CSV y revisar algún error al importar.
Cambios: añadí contactos que faltaban, cambié A Coruña y los IDs de impuestos a mano y comprobé los totales en Odoo.
