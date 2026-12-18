# Mis finanzas

App personal para llevar el control de ingresos, gastos, pagos fijos, bolsillos de ahorro, deudas y el saldo de la cuenta. Es una sola página web (`index.html`) hecha para funcionar como **artefacto de Claude** (claude.ai).

## Qué hace

- **Pendientes:** pagos fijos con su fecha de vencimiento (vencido / esta semana / al día), ingresos esperados y bolsillos por reponer.
- **Movimientos:** pagos, ingresos, ahorros y avances de bolsillo, con categoría, método (Bancolombia, Nequi, efectivo…), proyecto y soporte (foto, PDF o enlace).
- **Pagos fijos:** mensuales (con opción de "solo en estos meses"), por días (ej.: parqueadero), una sola vez o sin fecha fija; compartidos y por turnos.
- **Bolsillos:** saldo, meta, historial, avances y reposiciones.
- **Deudas:** saldo estimado, tasa estimada, cuotas restantes; se actualiza con los descuentos de nómina.
- **Saldo de cuentas:** parte de un saldo real y se mueve con cada registro.
- **Movimientos del banco:** lee (solo lectura) los correos de alertas de Bancolombia en Gmail y propone los movimientos para confirmarlos.
- Valores con decimales, copia de seguridad en CSV/JSON.

## Cómo funciona por dentro

La página usa el runtime de artefactos de Claude (`window.claude.use(...)`) para:

| Capacidad | Para qué |
|---|---|
| `db` + `user` | Guardar los datos de cada persona en su propio espacio privado (`data/users/<id>`) |
| `assets` | Subir soportes (fotos, PDF) |
| `downloads` | Descargar copias de seguridad |
| `mcp` (Gmail: `search_threads`, `get_thread`) | Leer alertas de Bancolombia |
| `desktop` | Instalarla como app de escritorio |

**Los datos no están en este repositorio.** El archivo solo tiene el código; cada persona que la use tiene sus propios registros.

Si se abre fuera de Claude (por ejemplo, con doble clic en el navegador), la página carga pero muestra que hay que abrirla con una sesión de Claude: sin el runtime no puede guardar nada.

## Cómo usarla

1. En Claude, pide: *"Publica este index.html como artefacto"* y adjunta el archivo (o pega su contenido).
2. Declara las capacidades: `db`, `user`, `assets`, `downloads`, `desktop` y `mcp` con Gmail (`search_threads`, `get_thread`).
3. Ábrela, ingresa el saldo de tu cuenta, crea tus bolsillos y tus pagos fijos.

Para usarla con otro banco, hay que ajustar la función `parseBank` (los patrones de texto de las alertas).

## Estructura del código

Todo está en `index.html`:

- Estilos por sección, al inicio de cada bloque.
- Script al final: utilidades (fechas, dinero), carga de datos, cálculos (`bolStats`, `acctBal`, `loanState`), vistas (`renderPend`, `renderMovs`, `renderFijos`, `renderBols`, `renderDeudas`, `renderBank`) y formularios.
