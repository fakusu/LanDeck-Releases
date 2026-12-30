# Política de Privacidad / Privacy Policy — LanDeck

**Última actualización / Last updated:** 2026-12-30

---

## Español

**LanDeck** es una aplicación gratuita diseñada para controlar tu PC con Windows desde tu dispositivo Android **exclusivamente a través de tu red local Wi-Fi (LAN)**.

### Recopilación de datos
- **No recopilamos, almacenamos ni compartimos ningún dato personal.**
- No utilizamos servidores en la nube, cuentas de usuario, analíticas, telemetría ni publicidad.
- Toda la comunicación (movimientos de mouse, pulsaciones de teclado, volumen y atajos) ocurre directamente entre tu teléfono y tu propia PC dentro de tu red local.
- El token de sesión y el `serverId` se guardan únicamente de forma local en tu dispositivo (`SharedPreferences` en Android y `%AppData%\LanDeck\` en Windows) para evitar pedirte el PIN cada vez que abrís la app.

### Permisos de Android utilizados
- `INTERNET`: necesario para comunicarse con LanDeck Server en tu red local Wi-Fi (WebSocket y UDP).
- `ACCESS_NETWORK_STATE` / `ACCESS_WIFI_STATE`: necesarios para detectar la red Wi-Fi local y realizar el auto-descubrimiento UDP.
- `WAKE_LOCK`: usado únicamente para activar el modo de baja latencia de Wi-Fi (`WIFI_MODE_FULL_LOW_LATENCY`) mientras la app está abierta en pantalla.

### Contacto
Si tenés preguntas o querés reportar un problema, abrí un issue en:  
https://github.com/fakusu/LanDeck-Releases/issues

---

## English

**LanDeck** is a free application designed to control your Windows PC from your Android device **exclusively over your local Wi-Fi network (LAN)**.

### Data Collection
- **We do not collect, store, or share any personal data.**
- There are no cloud servers, user accounts, analytics, telemetry, or ads.
- All communication (mouse movement, keyboard input, volume, and shortcuts) happens directly between your phone and your own PC on your local network.
- Your session token and `serverId` are stored strictly locally on your device (`SharedPreferences` on Android and `%AppData%\LanDeck\` on Windows) so you do not have to re-enter your PIN every time you open the app.

### Android Permissions Used
- `INTERNET`: required to communicate with LanDeck Server on your local Wi-Fi network (WebSocket and UDP).
- `ACCESS_NETWORK_STATE` / `ACCESS_WIFI_STATE`: required to detect local Wi-Fi interfaces for UDP auto-discovery.
- `WAKE_LOCK`: used exclusively to hold Wi-Fi in low-latency mode (`WIFI_MODE_FULL_LOW_LATENCY`) while the app is active on screen.

### Contact
For questions or bug reports, please open an issue at:  
https://github.com/fakusu/LanDeck-Releases/issues
