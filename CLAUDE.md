@AGENTS.md
<!-- Add anything Claude Code specific that other agents don't need -->

## Pendiente de Miguel (léelo al empezar la sesión)

**2026-12-16 · Certificación de gestión de proyectos.** Miguel quiere que la próxima vez que abra career-ops valores una certificación de gestión de proyectos y la incluyas en su ranking de aprendizaje.

1. Considera las opciones: PMP, CAPM, PRINCE2 Foundation/Practitioner, Scrum (PSM I) u otra que encaje mejor con su perfil (`cv.md`, `config/profile.yml`, `modes/_profile.md`).
2. Evalúala como el resto de opciones de formación (modo `training`): encaje con los roles que busca, coste, horas de preparación, requisitos de acceso (p. ej. PMP pide experiencia acreditada) y valor en las ofertas que ha evaluado.
3. Añádela al ranking de prioridades de estudio que career-ops escribe para learning-map (la ruta está en `publicacion.json` → `prioridades` del proyecto learning-map, un repositorio aparte: búscalo junto a esta carpeta, p. ej. `../learning-map`; si no lo encuentras, pregúntale a Miguel dónde está antes de seguir), con su veredicto. Es una guía: la decisión es de Miguel.
4. Cuéntaselo a Miguel en tu primera respuesta y, cuando lo haya visto, borra esta sección.

**2026-12-18 · Rechazo de Tandem Health (Medical Operations - Spain).** Miguel recibió hoy el email de rechazo de Tandem Health. Dicen que quieren seguir en contacto y le animan a vigilar futuras vacantes («as we continue to grow, there may be a role that aligns well with your background»).

1. En `data/applications.md`, busca la fila de Tandem Health · Medical Operations - Spain y actualízala (no crees una fila nueva): estado `Rejected` y en notas «2026-12-18: rechazo por email; quieren seguir en contacto para futuras vacantes». La fecha de la fila no cambia. Si no existe la fila, pregúntale a Miguel antes de añadirla (con un TSV en `batch/tracker-additions/` y `node merge-tracker.mjs`).
2. Si hay un seguimiento pendiente en `data/follow-ups.md` para esta candidatura, ciérralo.
3. Vigilar Tandem Health: añádela a `tracked_companies` de `portals.yml` con `enabled: true`, su `careers_url` (busca la página de empleo oficial; no se ha podido comprobar desde la nube qué ATS usa: si es Greenhouse, Ashby o Lever, `scan.mjs` la leerá sola) y una nota «Rechazo 2026-12-18 en Medical Operations - Spain; quieren seguir en contacto». Asegúrate de que `title_filter.positive` deja pasar roles como Medical Operations, Clinical Operations o Project Delivery (tienen otras vacantes en España, p. ej. Project Delivery Lead, Spain). Si una vacante nueva de Tandem Health encaja, avísale a Miguel y recuérdale que ya pasó por su proceso.
4. Cuéntaselo a Miguel en tu primera respuesta y, cuando lo haya visto, borra esta entrada.
