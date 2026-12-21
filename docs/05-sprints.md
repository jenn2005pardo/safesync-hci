# Sprint 1 — SafeSync

## Historias implementadas
- **HU-01:** Badge de sincronización en el visor (`En teléfono: Sí • En nube: Respaldado`) — H1 de Nielsen.
- **HU-02:** Bifurcación de acciones: **Liberar del celular** (neutro) vs. **Borrar todo** (destructivo).
- **HU-03:** Modal gráfico de prevención (feedforward): compara +1.4 GB liberados vs. respaldo protegido en Google Fotos.
- **HU-04:** Papelera local de 30 días y toast con **Deshacer** para restaurar archivos al dispositivo.
- **HU-05:** Galería con 3 archivos de demostración, barra de memoria de 64 GB y persistencia en `localStorage`.

## Diferencias con Figma y justificación
| Diferencia | Decisión | Dato que la justifica |
| --- | --- | --- |
| Barra de memoria real de 64 GB + pestaña Galería | Se deja | El 100 % de las 4 entrevistas reportó bloqueos críticos de memoria; Camila Morales usa un equipo de 64 GB. |
| Modal de confirmación en *Borrar todo* con botón *Mejor solo liberar del celular* | Se deja | El 75 % creía que la nube era una bóveda indestructible; redirige antes de perder recuerdos (H5 de Nielsen). |
| Ilustraciones SVG en lugar de `.mp4`/`.jpg` pesados | Se deja | Evita rutas rotas y carga rápido en celular y computador. |
| Papelera local de 30 días como pestaña interactiva | Se deja | Permite probar en vivo la Exploración Segura (Tidwell, Cap. 1) restaurando sin conexión. |