# Gestión de una incidencia de principio a fin: monitorización → ticket → resolución con SLA

Proyecto de laboratorio propio que simula el departamento de IT de una pequeña empresa. Muestra el ciclo
completo de una incidencia: el fallo se detecta solo, el ticket se abre solo y el técnico lo clasifica,
diagnostica, resuelve y documenta dentro del acuerdo de nivel de servicio (SLA).

🎥 **Vídeo (1:40, con voz y subtítulos):** [video-corto.mp4](video-corto.mp4)  ·  Versión completa de 4 min: _enlace de YouTube próximamente_

## Contexto
- **Empresa simulada:** dominio `lab.local` con Windows Server, un puesto de Ventas con Windows 11 y un
  servidor Linux de herramientas.
- **Objetivo:** que IT se entere de un fallo **antes de que el usuario llame**, y que la incidencia quede
  gestionada como en un service desk real (ITIL).

## Arquitectura
| Equipo | Sistema | Función |
|---|---|---|
| SRV-DC01 | Windows Server 2025 | Active Directory y DNS |
| PC-CLI01 | Windows 11 | Puesto de una empleada de Ventas |
| LNX-01 | Ubuntu + Docker | Zabbix 8 (monitorización) y GLPI 12 (tickets) |

Zabbix vigila los tres equipos y, cuando salta un problema, una acción crea el ticket en GLPI a través de su API.

## Flujo
1. **Todo en verde:** Zabbix monitoriza los tres equipos.
2. **Avería simulada:** se detiene el servicio de impresión (`Stop-Service Spooler`) en PC-CLI01.
3. **Detección:** Zabbix registra *"Spooler is not running"* con su gravedad y hora.
4. **Ticket automático:** GLPI abre el ticket #18 sin intervención humana.
5. **Clasificación (N1):** categoría *Hardware*, urgencia e impacto medios → prioridad media; asignación al técnico,
   respuesta a la usuaria y SLA estándar (TTO 4 h, TTR 2 días laborables).
6. **Diagnóstico con PowerShell:** el servicio está `Stopped` con inicio `Automatic` y sus dependencias
   (RPCSS, HTTP) funcionan → el fallo está en el propio Spooler.
7. **Solución:** `Start-Service Spooler`, verificación con `Get-Service` y Zabbix marca el problema como RESUELTO.
8. **Cierre:** diagnóstico y solución documentados en el ticket, estado *Resuelto*.

## Capturas
| Todo en verde | Zabbix detecta el fallo |
|---|---|
| ![Todo en verde](capturas/1-todo-en-verde.png) | ![Zabbix detecta](capturas/2-zabbix-detecta.png) |
| **Ticket automático en GLPI** | **Diagnóstico con PowerShell** |
| ![Ticket automático](capturas/3-ticket-automatico.png) | ![Diagnóstico](capturas/4-diagnostico.png) |
| **Ticket resuelto dentro del SLA** | |
| ![Ticket resuelto](capturas/5-ticket-resuelto.png) | |

## Métricas reales
| Hito | Hora |
|---|---|
| Zabbix detecta el problema | 27/12 14:03:18 |
| GLPI abre el ticket | 27/12 14:03:24 → **6 segundos** después |
| Primera respuesta a la usuaria | en menos de 20 minutos (SLA: 4 h) ✅ |
| Ticket resuelto | dentro del SLA de 2 días laborables ✅ |

## Lo que aprendí
- La monitorización proactiva cambia el soporte: el ticket existe antes de que el usuario note el problema.
- Clasificar bien (categoría, prioridad, SLA) es tan importante como arreglar: decide qué se atiende primero.
- Documentar diagnóstico y solución en el ticket ahorra tiempo la próxima vez que pase lo mismo.

## Herramientas
Windows Server 2025 · Active Directory · Windows 11 · Ubuntu · Docker · Zabbix 8 · GLPI 12 · PowerShell · ITIL · VMware Workstation
