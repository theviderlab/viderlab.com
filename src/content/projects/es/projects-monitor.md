---
title: Todas tus sesiones de Claude Code de un vistazo, en todas tus ventanas de VS Code
kicker: Projects Monitor · Open source · Herramientas para desarrolladores
summary: Una extensión de VS Code que muestra qué está haciendo cada sesión de Claude Code en cada ventana, te avisa cuando una te necesita y te lleva a ella con un clic. Además registra las horas trabajadas en cada proyecto. Publicada en el VS Code Marketplace y en Open VSX.
order: 8
size: small
status: Publicada · Open source
role: Diseño y desarrollo (proyecto personal)
period: Nov 2026 — hoy
stack: [TypeScript, VS Code Extension API, Claude Code hooks, PowerShell, Node.js test runner, GitHub Actions, vsce]
outcome: { value: '0', label: 'llamadas de red o telemetría' }
links:
  - { href: 'https://marketplace.visualstudio.com/items?itemName=theviderlab.projects-monitor', label: 'VS Code Marketplace' }
  - { href: 'https://open-vsx.org/extension/theviderlab/projects-monitor', label: 'Open VSX' }
  - { href: 'https://github.com/theviderlab/projects-monitor', label: 'Repositorio en GitHub (MIT)' }
shots:
  - { src: projects-monitor/cover, label: 'El árbol de proyectos en la barra lateral y los conteos de sesiones en la barra de estado' }
  - { src: projects-monitor/time-report, label: 'Reporte de tiempos: horas totales, barras diarias y tabla' }
---

## El problema

Cuando trabajas en varios proyectos a la vez, cada uno tiene su ventana de VS Code y su sesión de Claude Code. El agente avanza solo, pero no te avisa cuando termina ni cuando está esperando que apruebes un permiso. Para saberlo, tienes que ir de ventana en ventana.

Eso hace perder tiempo en los dos sentidos: Claude se queda bloqueado esperando una aprobación y no te enteras, o cambias a una ventana donde todavía estaba trabajando, o donde se había detenido por un límite de uso o un error de autenticación.

## La idea central

Claude Code expone **hooks**: puntos del ciclo de vida del agente que ejecutan un comando propio. Projects Monitor los usa para saber, sin cambiar nada en el agente, cuándo empieza un turno, cuándo necesita un permiso, cuándo termina y cuándo falla, y lo muestra todo en un solo lugar.

## Qué hace

- **Seis estados por sesión:** trabajando, necesita permiso, necesita respuesta, inactiva, error y terminada. La diferencia clave es entre *te necesita* (un proceso está detenido esperándote) e *inactiva* (todo bien), y eso permite ordenar la lista por urgencia sin ruido.
- **Árbol de proyectos** en su propia vista de la barra de actividad, armado desde una carpeta de archivos `.code-workspace`, con cada proyecto marcado por el estado más urgente de sus sesiones. Un clic salta a su ventana o lo abre.
- **Barra de estado y quick pick** (`Ctrl+Alt+M`) con todas las sesiones ordenadas por urgencia.
- **Notificaciones** con Ir, Posponer y Descartar, mostradas una sola vez en la ventana que estás mirando; una notificación de Windows cuando ninguna ventana de VS Code tiene el foco; proyectos prioritarios con sonido.
- **Horas por proyecto, sin cronómetros:** el tiempo de trabajo de Claude, el tiempo con tu ventana en foco y las entradas manuales, combinados en un reporte con exportación a CSV y *Copiar como imagen*.

## Decisiones de diseño

- **Monitoreo pasivo.** El reporter solo escribe en su propia carpeta de datos, siempre termina bien y nunca bloquea una herramienta: no cambia cómo se comporta Claude.
- **Transparente sobre lo que toca.** Al instalar los hooks muestra antes cada cambio en la configuración de Claude Code y guarda una copia de seguridad; desinstalar la extensión los quita. Un comando *Check Setup* diagnostica la instalación.
- **Privada por diseño.** Nada sale de tu máquina: sin llamadas de red, sin telemetría, y los prompts nunca se guardan.
- **Muchas ventanas, una sola vista.** Las ventanas de VS Code se coordinan con archivos compartidos, con escrituras atómicas y bloqueos, para que cada alerta se muestre una sola vez.
- **Límites honestos.** Cuando Claude Code no da ninguna señal (por ejemplo, un permiso aprobado a mano), la sesión aparece como *probablemente respondida* en vez de mantener una falsa alarma.

## Calidad

242 tests unitarios con el test runner de Node, que usan eventos reales de los hooks de Claude Code como fixtures, más tests del reporter de PowerShell. El CI en Windows corre la verificación de tipos, los tests, el empaquetado y un control del contenido del paquete; los releases se disparan por tag. Cada decisión de diseño está registrada en un documento de arquitectura y 69 decisiones escritas, tras spikes que validaron cada supuesto.

## Cómo empezar

Requisitos: Windows 10 u 11, VS Code 1.90+ y Claude Code. Instala **Projects Monitor** desde el [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=theviderlab.projects-monitor) o [Open VSX](https://open-vsx.org/extension/theviderlab/projects-monitor), acepta *Install Hooks…* al primer inicio y reinicia las sesiones de Claude Code que tuvieras abiertas. Los detalles están en el [README del repositorio](https://github.com/theviderlab/projects-monitor#readme).
