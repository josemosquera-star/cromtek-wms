# Bodega Cromtek (WMS)

WMS que reemplaza al Check. La app es una sola página (`index.html`) publicada con GitHub Pages:
https://josemosquera-star.github.io/cromtek-wms/

## Cómo funciona

- **Base de datos:** desde el 15-12-2026, esquema `wms` del proyecto Supabase compartido `cromtek-operaciones` (la URL está en `index.html`; el cliente se crea con `{ db: { schema: 'wms' } }`). El proyecto anterior `cromtek-wms` queda como respaldo.
- Si la app entra pero no muestra datos (la API responde "function not found"), recargar la caché de la API con `notify pgrst, 'reload schema';`.
- **El stock nunca se edita a mano.** Todo cambio es una fila en `movimientos` y un trigger actualiza `stock`. Los movimientos no se pueden modificar ni borrar: un error se corrige con otro movimiento (por ejemplo, un ajuste con motivo).
- **Tipos de movimiento:** `carga_inicial`, `recepcion`, `almacenaje`, `despacho`, `traspaso`, `ajuste`, `devolucion`, `conversion`.
- **Seguridad:** RLS activo y sin políticas sobre las tablas. La app solo llama funciones `wms_*` (security definer), y solo pueden usarlas usuarios con sesión que estén en `usuarios`.
- **Códigos:** el maestro viene de Laudus (`productos`). Los códigos viejos se traducen con `equivalencias`, así que buscar por un código antiguo igual encuentra el producto.

## Funciones de la app (RPC)

| Función | Qué hace |
|---|---|
| `wms_buscar(q)` | Busca por código, descripción o P/N |
| `wms_stock_sku(sku)` / `wms_stock_ubicacion(ubic)` | Stock por producto o por ubicación |
| `wms_recepcion(po, lineas)` | Recibe una PO. Lo de stock queda en `Recepcion`; lo de cross dock en `Despacho - Erick` |
| `wms_mover(...)` | Almacenaje (desde Recepcion) o traspaso |
| `wms_despacho(nv, lineas)` | Despacha una NV, todo o nada |
| `wms_ajustar(sku, ubic, contado, motivo)` | Deja el stock en lo contado; el motivo es obligatorio |
| `wms_devolucion(doc, motivo, lineas)` | Devoluciones |
| `wms_movimientos(sku, doc)` | Historial de movimientos |
| `wms_laudus_oc(po)` / `wms_laudus_nv(nv)` + `wms_laudus_leer(id)` | Trae las líneas de una PO o NV desde Laudus (asíncrono) |

## Laudus

Laudus se consulta a través de la cola del agente en el proyecto "Workflows n8n" (`comex_laudus_cola`). Las funciones `laudus_pedir`/`laudus_leer` usan la extensión `http`; la URL, la key y el token están en la tabla `config`. **El agente corre en el PC de Jose.** Si ese PC está apagado, la app permite ingresar las líneas a mano.

## Cuadratura con Laudus

- `cuadratura` guarda una foto por fecha.
  - La foto del 03-12 es la base heredada del Check.
  - La del 08-12 es el inicio del WMS.
- Cada código queda con un estado (Nuevo / Cambió / Sigue igual / Resuelto) respecto de la foto anterior, más una explicación.
- Para tomar una foto nueva (admin, desde SQL): `select cuadratura_pedir();`, esperar unos 20 segundos y luego `select cuadratura_procesar();`. El resultado queda en la vista `cuadratura_ultima`.

## Usuarios

Se crean en Supabase Auth (correo y clave) y además deben estar en `usuarios` (correo, nombre y rol `bodega` o `admin`). El nombre es el que aparece en el historial.
