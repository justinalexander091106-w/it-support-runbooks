# IT Support Runbooks

Procedimientos de resolución de incidencias frecuentes en un **service desk**, escritos como artículos de una base de conocimiento. Siguen un enfoque **ITIL**: diagnóstico ordenado, resolución, verificación con el usuario y cierre documentado del ticket.

Los procedimientos se basan en el entorno de mi [homelab](https://github.com/justinalexander091106-w/homelab) (dominio `lab.local`, controlador de dominio `SRV-DC01`).

| Runbook | Categoría |
|---|---|
| [RB-01 · Cuenta de Active Directory bloqueada](runbooks/01-cuenta-ad-bloqueada.md) | Acceso / Cuentas |
| [RB-02 · Usuario sin acceso a una carpeta compartida](runbooks/02-sin-acceso-carpeta-compartida.md) | Acceso / Permisos |
| [RB-03 · El equipo no encuentra el dominio](runbooks/03-equipo-no-encuentra-dominio.md) | Red / Dominio |
| [RB-04 · La impresora no imprime](runbooks/04-impresora-no-imprime.md) | Hardware / Impresión |

## Criterios comunes

**Prioridad = Impacto × Urgencia**

| | Urgencia alta | Urgencia media | Urgencia baja |
|---|---|---|---|
| **Impacto alto** (toda la empresa o un servicio crítico) | P1 | P2 | P3 |
| **Impacto medio** (un departamento) | P2 | P3 | P4 |
| **Impacto bajo** (un usuario) | P3 | P4 | P5 |

**Incidencia o petición**
- **Incidencia:** algo que funcionaba ha dejado de funcionar (no puedo imprimir).
- **Petición de servicio:** algo nuevo que se solicita (quiero acceso a la carpeta de RRHH). Necesita aprobación.
- **Problema:** la causa raíz de incidencias que se repiten.

**Toda nota de cierre incluye:** síntoma, causa, acción realizada y verificación con el usuario.
