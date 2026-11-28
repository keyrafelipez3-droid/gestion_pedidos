# Nami · Pedidos de comida

[![CI](https://github.com/keyrafelipez3-droid/gestion_pedidos/actions/workflows/ci.yml/badge.svg)](https://github.com/keyrafelipez3-droid/gestion_pedidos/actions/workflows/ci.yml)

Plataforma **multi-negocio** para tomar y gestionar pedidos de comida: menú digital, pedidos en mesa, para recoger o a domicilio, cocina, caja, reparto con seguimiento en mapa y panel de administración. Desarrollada con **Flutter** y **Firebase** en Cochabamba, Bolivia.

**Pruébala:** <https://gestion-pedidos-univalle.web.app> (web) · APK para Android.

Autoras: Alaitz Keyra Felipez Ledezma y Susan Dilana Romero Valdez.

## Qué hace

| Rol | Funciones principales |
|---|---|
| **Cliente** | Menú con fotos y alérgenos, carrito, pedido en mesa, para recoger o delivery (por zonas con costo de envío), pedidos programados, cupones, propina, datos de factura (NIT), pago en efectivo, transferencia o QR, seguimiento en vivo con mapa, avisos de estado, "volver a pedir", reseñas. App en español, inglés, portugués y francés. |
| **Cocina** | Lista y **tablero para tablet** con tiempo de espera por colores, alergias resaltadas, notas traducidas automáticamente y **comanda para impresora térmica** (sin precios). |
| **Cajero** | Pedidos recibidos, mesas, caja con cierre ciego, cobros y **rendición del efectivo de los repartidores**. |
| **Repartidor** | Toma pedidos listos, comparte su ubicación, ve lo que debe cobrar y entregar en caja, y sus propinas del día. |
| **Administrador** | Sucursales, horarios, zonas de delivery, catálogo con stock, empleados, **permisos ajustables por rol**, clientes, reseñas, cupones, ventas con exportación a **Excel**, registro de actividad. |
| **SuperAdmin** | Negocios, personalización de marca, **solicitudes de restaurantes nuevos**, versiones de la app (aviso de actualización) y errores de la app. |

## Marca y diseño

**Nami** (de "ñam") es la marca de la plataforma. El logo cambia según el momento del día: plato verde en la mañana, plato locoto con vapor de ají en la tarde y cuchara en la noche.

| Token | Color | Uso |
|---|---|---|
| Berenjena | `#2A1730` | Texto, logo, paneles de marca |
| Locoto | `#C2301A` | Botones y acciones principales (en modo oscuro `#FF7A5C`) |
| Ají amarillo | `#FFB020` | Detalles: vapor del logo, estrellas |
| Huacataya | `#2F7D5B` | Éxito / disponible |
| Masa | `#F7F4F8` | Fondo general (las tarjetas van en blanco) |

Tipografía: **Bricolage Grotesque** (títulos) y **Figtree** (texto). Botones tipo píldora y tarjetas "plato" (blancas, sin borde, sombra corta). Cada restaurante puede seguir cambiando colores, tipografía y estilo en Personalización. Diseño de Susan Dilana Romero Valdez.

## Seguridad

- Reglas de Firestore por rol y por negocio (multi-tenant): cada escritura valida **quién** y **qué campos**; el servidor rechaza precios de envío alterados, descuentos mayores al cupón, estados inventados, etc.
- Verificación en dos pasos (TOTP) con app autenticadora: la app se la pide activar a todo el personal antes de entrar a su panel y, una vez activa, Firebase pide el código en cada inicio de sesión. Para los clientes es opcional. Además: contraseñas fuertes, cierre por inactividad, confirmación de identidad para acciones sensibles y verificación de correo para clientes.
- Acuerdo de confidencialidad firmado por el personal y aceptación de términos por los clientes, con versión y fecha del servidor.
- Registro de actividad que no se puede editar ni borrar.

## Calidad

- **Pruebas automáticas:** 158 pruebas en Dart (`test/`, 33 archivos) y 156 pruebas de las reglas de seguridad en el emulador de Firestore (`test_reglas/`).
- **Integración continua:** GitHub Actions ejecuta en cada Pull Request el análisis, las pruebas, la compilación web y las pruebas de reglas (`.github/workflows/ci.yml`).
- Modo sin conexión en el celular (copia local de hasta 100 MB; en la web no se guarda copia porque la computadora de la caja suele ser compartida), registro automático de errores y listas que se cargan por partes.

## Tecnología

- Flutter 3.35.7 (Material 3) · Dart 3.9.2
- Firebase: Authentication (con MFA), Cloud Firestore, Hosting, App Check (preparado)
- flutter_map + OpenStreetMap (mapa) y Nominatim (búsqueda de direcciones), geolocator, url_launcher, phone_numbers_parser, archive (Excel)
- Fotos en Cloudinary (plan gratuito; Firebase Storage pide el plan Blaze) y traducción de notas con MyMemory
- Funciona con el **plan gratuito** de Firebase. Las funciones de servidor que necesitan el plan Blaze ya están escritas en `functions/` y se activan cuando haga falta (ver `functions/README.md`).

## Cómo ejecutarla

1. Instala Flutter 3.35.7 (con versiones más nuevas `camera_web` no compila para web) y verifica con `flutter doctor`.
2. `flutter pub get`
3. La configuración de Firebase del proyecto `gestion-pedidos-univalle` ya está incluida (`lib/firebase_options.dart`). Para otro proyecto: `flutterfire configure`.
4. Publica reglas e índices: `firebase deploy --only firestore`
5. `flutter run -d chrome` (o el dispositivo que prefieras).

**Pruebas:** `flutter test` · reglas: `cd test_reglas && npm install && npm test` (necesita Node 24 y Java 21).

**Publicar la web:** `flutter build web --release` y `firebase deploy --only hosting`.

**APK firmada:** crea `android/key.properties` con los datos de tu llave (nunca se sube a GitHub) y ejecuta `flutter build apk --release`.

**Copia de seguridad:** `cd scripts/respaldo && npm install && node respaldo.js ruta/a/serviceAccountKey.json`.

## Estructura

```
lib/
  config/      datos de la plataforma (AppConfig)
  l10n/        traducciones (es, en, pt, fr)
  legal/       términos, privacidad y acuerdo del personal
  models/      modelos de datos
  screens/     pantallas por rol (cliente, cajero, cocina, repartidor, admin, superadmin, cuenta)
  services/    acceso a Firebase y lógica de negocio
  theme/       tokens de diseño y marca
  utils/       utilidades (teléfonos, reportes, formato, comanda)
  widgets/     componentes reutilizables
assets/            imágenes, sonido de pedido nuevo y fuente Poppins
test/              pruebas unitarias (Dart)
test_reglas/       pruebas de las reglas de seguridad (emulador)
functions/         funciones del servidor (preparadas para el plan Blaze)
scripts/respaldo/  copia de seguridad de Firestore
scripts/demo/      datos de demostración (restaurantes, pedidos, fotos, directorio)
docs/              manual técnico, manual de usuario, guía de la consola, Play Store
firestore.rules / firestore.indexes.json
```

## Flujo de trabajo con Git

Ramas `feature/...` o `fix/...` desde `develop`, Pull Request a `develop` con las revisiones de CI en verde, y luego `develop` → `main`. No se hace commit directo a `main` ni a `develop`.

## Antes de vender a un negocio

- Cambiar OpenStreetMap/Nominatim por un proveedor de mapas con licencia comercial (constantes en `lib/config/app_config.dart`).
- Revisión de los textos legales por un abogado y de la facturación por un contador.
- Restringir la clave de API de Firebase y activar App Check.
- Pasar al plan Blaze para notificaciones push y validación de totales en el servidor (`functions/`).
