# 📐 Architectural Analysis

La arquitectura de SecretSpot se compone de:

- **Frontend:** Desarrollado en React Native con navegación por tabs.
- **Backend:** Firebase para autenticación, base de datos y notificaciones.
- **Manejo de estado:** Context API para usuarios y lugares desbloqueados.
- **Acceso offline:** Uso de AsyncStorage para almacenar datos locales.
- **Módulos principales:**
  - Explorar: Lista de lugares secretos bloqueados con pistas.
  - Chatbot: Asistente que recomienda experiencias según intereses.
  - Escáner QR: Permite desbloquear lugares físicos.
  - Mis Lugares: Visualización de lugares desbloqueados.
  - Perfil: Información del usuario y ajustes.

---

# ✅ Success Criteria

- El usuario puede registrarse o iniciar sesión sin errores.
- El escaneo de QR desbloquea un lugar en menos de 3 segundos.
- El chatbot sugiere correctamente lugares según los intereses seleccionados.
- Las notificaciones se reciben correctamente en el 90% de los dispositivos probados.
- Los lugares desbloqueados permanecen disponibles sin conexión.
- El sistema se mantiene estable con al menos 100 usuarios activos simultáneos.

---

# 👤 User Stories

- Como usuario nuevo, quiero registrarme para guardar mi progreso.
- Como explorador, quiero recibir pistas para descubrir lugares cercanos.
- Como usuario, quiero escanear un QR en un lugar físico y desbloquearlo.
- Como usuario, quiero ver todos los lugares secretos que ya he desbloqueado.
- Como usuario, quiero recibir notificaciones cuando haya nuevos retos o lugares cerca.
- Como usuario, quiero acceder a la información de los lugares desbloqueados aunque no tenga conexión.

---

# 📋 Requirements

### Funcionales:
- Registro y login mediante correo electrónico o Google.
- Exploración de lugares bloqueados con pistas visuales.
- Desbloqueo de lugares mediante escaneo de código QR.
- Interacción con chatbot de recomendaciones.
- Visualización de lugares desbloqueados con detalles.
- Envío de notificaciones sobre nuevos lugares disponibles.
- Acceso sin conexión a lugares ya desbloqueados.

### No funcionales:
- Compatible con Android e iOS.
- Tiempo de respuesta menor a 3 segundos en operaciones clave.
- Interfaz visual coherente con diseño en Figma.
- Seguridad en el manejo de datos personales (Firebase Auth).
- Consumo eficiente de batería y datos móviles.

---

# ⚠️ Risks

- Fallos de escaneo QR en dispositivos con mala cámara.
- Pérdida de conexión durante procesos críticos (registro, escaneo).
- Errores en sugerencias del chatbot si no hay datos suficientes.
- Vulnerabilidad en el almacenamiento local si no se encripta correctamente.
- Fallos en la entrega de notificaciones por configuraciones del dispositivo.

---

# ⛔ Constraints

- El desarrollo debe completarse antes del 21/26 de junio.
- Solo se permite una API externa (Google Places) y una librería externa (lector QR).
- El equipo cuenta con recursos y tiempo limitados.
- El diseño de UI/UX debe estar alineado con Figma y mantenerse simple para MVP.

---

# 🔁 Client-Server Model

SecretSpot utiliza Firebase como backend para:

- Autenticación de usuarios.
- Almacenamiento de lugares desbloqueados por usuario.
- Consulta de datos de lugares y pistas.
- Envío de notificaciones push.
- Chatbot con lógica básica en el cliente (sin IA externa).

El cliente (app móvil) consume estos servicios a través de peticiones HTTPS, mientras que los lugares desbloqueados se almacenan también localmente para uso offline.

---

# 📡 Conway’s Law aplicado

La estructura modular de la app refleja cómo se organiza el desarrollo del proyecto:

- Cada sección (exploración, escáner, chatbot, perfil) se desarrolla como componente independiente.
- La comunicación entre estos módulos es clara y controlada, replicando una estructura de equipo ágil y distribuida.
- Esta organización permite paralelizar el trabajo y facilita la escalabilidad del sistema en el futuro.

