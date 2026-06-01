# Sistema de Pedidos - Validación Arquitectónica (UFPS)

![Arquitectura](https://github.com/juandiego305/Contreras-post2-u12/actions/workflows/arquitectura.yml/badge.svg)

## Descripción
Este repositorio contiene la implementación final de la Unidad 12, consolidando un diseño basado en **Arquitectura Hexagonal**. Para garantizar que el código se mantenga limpio y no degrade con el tiempo, se ha implementado validación arquitectónica continua utilizando **ArchUnit** y GitHub Actions.

## Validación Arquitectónica (ArchUnit)
Las siguientes 5 reglas se verifican automáticamente en cada *push*:
1. **Dominio Aislado:** El paquete de dominio no tiene dependencias hacia infraestructura ni adaptadores.
2. **Controladores Restringidos:** La capa REST solo puede comunicarse con el sistema mediante la Fachada.
3. **Puertos de Dominio:** Todos los puertos del dominio están definidos estrictamente como interfaces.
4. **Implementación de Procesadores:** Las clases dentro de `adaptadores.procesadores` implementan correctamente `ProcesadorPedido`.
5. **Infraestructura Aislada:** Las clases de infraestructura tienen prohibido el acceso directo a los adaptadores REST.

## Architecture Decision Records (ADRs)
Las decisiones críticas de diseño se encuentran documentadas en la carpeta `docs/adr/`:
* [ADR-001: Arquitectura Hexagonal para aislar el dominio](./docs/adr/ADR-001.md)
* [ADR-002: Factory + Strategy para selección de procesador](./docs/adr/ADR-002.md)
* [ADR-003: Spring Events (Observer) para notificaciones](./docs/adr/ADR-003.md)

---
**Autor:** Juan Diego Contreras Garcia (2026)
