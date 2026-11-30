# Mis gastos con tarjeta (app instalable + sincronizada)

Archivos: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png

## 1. Publicarla (hace falta HTTPS)
GitHub Pages (gratis):
1. Creá un repositorio nuevo y subí estos 5 archivos a la raíz.
2. Settings -> Pages -> Deploy from a branch -> main / root.
3. En un minuto queda en https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/

## 2. Instalarla en el celular
Abrí esa dirección en Chrome (Android) -> menú ⋮ -> "Instalar app" o "Agregar a la pantalla de inicio".
En iPhone: Safari -> Compartir -> "Agregar a inicio".

## 3. Conectar Google Drive (una sola vez)
1. console.cloud.google.com -> crear proyecto.
2. APIs y servicios -> Biblioteca -> activar "Google Drive API".
3. Pantalla de consentimiento de OAuth -> Externo -> tu mail -> alcance drive.file. Publicala ("En producción"), o agregate como usuario de prueba.
4. Credenciales -> ID de cliente de OAuth -> Aplicación web. En "Orígenes de JavaScript autorizados" poné https://TU-USUARIO.github.io (solo el origen, sin la ruta del repo).
5. Copiá el Client ID, pegalo en la app (pestaña Ajustes -> Sincronizar con Google Drive) y tocá Conectar.
6. Repetí el paso 5 en el celular con el mismo Client ID.

La sesión de Google dura 1 hora: pasado ese tiempo tocá "☁ Sincronizar" y listo.

## 4. APK (opcional)
Con la app ya publicada, pwabuilder.com puede generar un APK a partir de esa URL.

## Novedades
- Presupuesto por categoría (Ajustes) con avisos en Resumen.
- Gastos hormiga por comercio (pestaña Recortar).
- "Ver en pesos de hoy": ajusta gastos viejos por una inflación mensual estimada que cargás vos.
- Respaldo: exportar/importar copia en JSON (importar suma, no borra).
- Bloqueo con PIN (simple, no cifra los datos).
- Cripto en vivo (Binance) y acciones (Data912, con demora). Solo funciona en la versión alojada con HTTPS.

## Actualización automática
- Precios: dólar oficial (Ámbito → DolarApi → Bluelytics), acciones (Data912, con demora) y cripto (Binance → CoinGecko). Se actualizan al abrir, al volver a la app y cada pocos minutos. En Ajustes → "Conexiones de precios" ves cuáles funcionan.
- Google Drive: después de la primera conexión sincroniza sola (al abrir, al cambiar datos y cada 3 minutos). Si el navegador bloquea la renovación silenciosa, tocá "Sincronizar".

## Planilla de cierres diarios
Hay una Google Sheet "Seguimiento de precios y cierres diarios" con el cierre diario de los últimos 60 días (GOOGLEFINANCE). Cambiá los tickers de la columna B por los tuyos.
