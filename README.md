# Analizador de técnica

Web app (instalable en el móvil) que revisa la técnica de sentadilla, peso muerto y press de banca a partir de un vídeo o de la cámara en directo.

- Detección de postura en el propio navegador con MediaPipe Pose (`pose_landmarker_full.task`, Google, licencia Apache 2.0). La imagen no sale del dispositivo.
- Vista 3D navegable del movimiento con three.js (MIT).
- `sw.js` guarda la app para abrirla sin conexión.

Para instalarla: abre la web en el móvil y elige «Añadir a pantalla de inicio».
