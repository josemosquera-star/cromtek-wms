# Bodega Cromtek (WMS)

This WMS replaces Check. The app is a single page (`index.html`) published with GitHub Pages:
https://josemosquera-star.github.io/cromtek-wms/

## How it works

- **Database:** Supabase project `cromtek-wms` (ref `dihnxakgnlcgcepjukxy`, sa-east-1).
- **Stock** is never edited directly. Every change is a row in `movimientos`, and a trigger updates `stock`. Rows in `movimientos` cannot be modified or deleted; you fix a mistake with a new movement, such as an adjustment with a reason.
- **Movement types:** `carga_inicial`, `recepcion`, `almacenaje`, `despacho`, `traspaso`, `ajuste`, `devolucion`, `conversion`.
- **Security:** RLS is on and there are no table policies. The app only calls `wms_*` functions (security definer), and only signed-in users who are listed in `usuarios` can run them.
- **Codes:** the product master comes from Laudus (`productos`). Old codes are translated through `equivalencias`, so an old code still finds the product.

## App functions (RPC)

| Function | What it does |
|---|---|
| `wms_buscar(q)` | Search by code, description or P/N |
| `wms_stock_sku(sku)` / `wms_stock_ubicacion(ubic)` | Stock by product or by location |
| `wms_recepcion(po, lineas)` | Receive a PO. Stock lines go to `Recepcion`, cross-dock lines to `Despacho - Erick` |
| `wms_mover(...)` | Putaway (from Recepcion) or transfer |
| `wms_despacho(nv, lineas)` | Dispatch an NV, all or nothing |
| `wms_ajustar(sku, ubic, contado, motivo)` | Adjust stock to the physical count; a reason is required |
| `wms_devolucion(doc, motivo, lineas)` | Returns |
| `wms_movimientos(sku, doc)` | Movement history |
| `wms_laudus_oc(po)` / `wms_laudus_nv(nv)` + `wms_laudus_leer(id)` | Fetch PO or NV lines from Laudus (asynchronous) |

## Laudus

Laudus is reached through the agent queue in the "Workflows n8n" project (`comex_laudus_cola`). The database function `laudus_pedir`/`laudus_leer` uses the `http` extension; the URL, key and token are stored in the `config` table. **The agent runs on Jose's PC.** If the PC is off, the app lets you type the lines by hand.

## Laudus reconciliation

- `cuadratura` keeps one snapshot per date.
  - The first snapshot (03-12) is the baseline inherited from Check.
  - The 08-12 snapshot is the WMS start.
- Each row's state is one of Nuevo / Cambió / Sigue igual / Resuelto, compared with the previous snapshot. Each row also has an explanation.
- To take a new snapshot (as admin, from SQL): `select cuadratura_pedir();`, wait about 20 seconds, then `select cuadratura_procesar();`. The result is in the `cuadratura_ultima` view.

## Users

Users are created in Supabase Auth (email and password) and must also be added to `usuarios` (email, name, role `bodega` or `admin`). The name is what appears in the history.
