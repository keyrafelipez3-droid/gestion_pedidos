# Manual técnico de Nami

## Arquitectura

- **App**: Flutter (web, Android). Código en `lib/`:
  - `config/` constantes (`app_config.dart`: nombre, URLs, App Check, correo de privacidad).
  - `models/` modelos (`pedido_models.dart`, etc.).
  - `services/` acceso a Firebase, un servicio por tema (pedidos, cupones, caja, auth...).
  - `screens/` pantallas por rol: `cliente`, `cajero`, `cocina`, `repartidor`, `admin`, `superadmin`, `cuenta`.
  - `l10n/` traducciones (en, pt, fr). La función `tr('texto en español')` traduce.
  - `legal/` textos legales y acuerdo del personal.
- **Backend**: Firebase en plan Spark (gratuito).
  - Authentication (correo y contraseña, verificación en dos pasos TOTP).
  - Cloud Firestore (base de datos) con `firestore.rules` y `firestore.indexes.json`.
  - Hosting (versión web, carpeta `build/web`).
  - `functions/` tiene funciones escritas pero **no desplegadas** (necesitan Blaze).

## Datos principales en Firestore

| Colección | Contenido | Subcolecciones |
|---|---|---|
| `usuarios/{uid}` | Perfil, rol, negocio y sucursal | `misNegocios`, `carritoItems`, `direcciones`, `favoritos`, `dispositivos` (preparada para avisos push) |
| `negocios/{id}` | Restaurante | `privado`, `publico`, `cupones` (con `usos`), `actividad`, `clientes`, `resenas`, `reclamos` |
| `sucursales/{id}` | Sucursal de un negocio | `horarios`, `mesas` |
| `categorias`, `productos`, `complementos`, `variantes` | Catálogo (cada documento lleva `idNegocio`) | |
| `pedidos/{id}` | Pedido sin datos personales | `detalle`, `historialEstados`, `control`, `privado` (dirección, teléfono, NIT) |
| `cajas/{id}` | Apertura y cierre de caja | `movimientos` |
| `codigosNegocio/{codigo}` | Código de acceso de cada restaurante | |
| `solicitudesNegocio/{uid}` | Pedido de alta de un restaurante | |
| `directorio/{idNegocio}` | Lista pública de restaurantes del inicio de sesión | |
| `plataforma/...` | Versión mínima de la app y datos de la plataforma | |
| `erroresApp/{id}` | Errores registrados por la app | |

## Reglas de seguridad (resumen)

- Cada rol solo lee y escribe lo de su negocio y su sucursal.
- La app pide al personal activar la verificación en dos pasos antes de entrar a su panel; una vez activa, Firebase pide el código en cada inicio de sesión. Las reglas no comprueban el segundo factor.
- La cocina no puede leer `privado/contacto`. El repartidor solo mientras el pedido está Listo, En camino o En el lugar.
- Los clientes no pueden listar cupones (solo consultar uno por código), y cada cupón es de un solo uso por cliente.
- Los pedidos se validan al crearlos: precios, totales, cupón y control de cantidad.
- Al eliminar una cuenta se limpian los datos personales de sus pedidos terminados.

Las reglas no son filtros: cada consulta de la app debe llevar los mismos filtros que piden las reglas.

## Pruebas

```
flutter analyze
flutter test
cd test_reglas
npm test          (necesita Node 24 o más y Java 21 o más)
```

## Despliegue

```
flutter build web --release
firebase deploy --only firestore:rules,firestore:indexes,hosting --project gestion-pedidos-univalle
flutter build apk --release --split-per-abi
```

Cuando cambian las reglas de pedidos, publica juntas las reglas, la web y la APK nueva: una APK vieja no puede crear pedidos con reglas nuevas.

## Scripts (`scripts/`)

Todos necesitan `npm install` la primera vez y la llave de servicio.

| Script | Uso |
|---|---|
| `respaldo/respaldo.js` | `node respaldo.js ruta\serviceAccountKey.json` copia toda la base a JSON. Guarda la copia en un lugar seguro: tiene datos personales |
| `demo/datos_demo.js` | Datos de demostración. `--listar`, `--pulir`, `--mover-fechas --todos --dia AAAA-MM-DD`, `--ampliar --todos --dia AAAA-MM-DD` (60 días de historial), `--refrescar`, tope `--max` |
| `migracion-seguridad/migrar-privacidad.js` | Mueve los datos de contacto de pedidos antiguos a `privado/contacto`. Sin `--aplicar` solo muestra lo que haría |

Límites del plan gratuito: 50.000 lecturas y 20.000 escrituras por día. No corras dos scripts grandes el mismo día.

## Respaldo y recuperación

1. Haz un respaldo antes de cada despliegue grande.
2. Si unas reglas nuevas fallan, vuelve a publicar las anteriores desde Firebase Console → Firestore → Reglas → historial.
3. Si se pierde un dato, búscalo en el último respaldo y vuelve a crearlo a mano o con un script.
