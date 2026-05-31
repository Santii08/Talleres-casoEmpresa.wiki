# Sistema de Gestión de Encuestas Académicas

 AREM — Arquitectura Empresarial ·  Universidad de La Sabana ·  2025

**Autores:**
- Daniel Santiago Ramírez Chinchilla
- Julian Andrés Pedraza Padilla
- Juan Pablo Aponte Veloza

---
Anexo de los primeros talleres

github.com/Juan-Pablo-Aponte/taller-1-BPMN/wiki/3.Informe-Explicativo-del-Caso-de-nuestro-cliente


https://github.com/Santii08/-Taller-2-Modelo-de-Informaci-n-y-Diagrama-de-Contexto/wiki/2.Informe-del-Caso-cliente-‐-Desiciones


---
## Introducción

Este proyecto documenta el análisis y diagnóstico del sistema actual de gestión de encuestas académicas de la Universidad de La Sabana. El sistema no es una plataforma centralizada, sino un proceso híbrido que combina una plataforma SaaS del proveedor, Microsoft Excel, Teams y correo institucional, operados con alta intervención manual por parte de la Directiva.

## Mapa de infraestructura tecnológica

Describe las cuatro zonas funcionales del sistema: el proveedor externo que centraliza las respuestas, la directiva que procesa y distribuye la información, el canal de distribución (Teams, correo, OneDrive) y los receptores finales (directores de programa y profesores). Se identifican cinco flujos de datos, la mayoría de carácter manual.

## Diagnóstico técnico

Análisis de los principales problemas operativos del sistema, organizados en tres categorías:

- **Cuellos de botella** (CB-01 a CB-05): reporte no segmentado, ciclo manual repetido por carrera, punto único de falla humano, ausencia de integración entre sistemas y recordatorios semi-manuales.
- **Debilidades técnicas** (DT-01 a DT-06): uso de Excel como canal de entrega, falta de trazabilidad, datos duplicados manualmente, sin portal en tiempo real, sin control de versiones y proceso no documentado.
- **Oportunidades de mejora** (OM-01 a OM-06): segmentación automática en el proveedor, integración vía API, automatización de recordatorios, portal para directores, registro de confirmaciones y dashboard centralizado.

## Matriz de priorización

Tabla de siete ítems que cruza cada problema con su oportunidad de mejora asociada, valorados según impacto y esfuerzo. Las acciones de mayor prioridad son la segmentación automática en el proveedor y la automatización de recordatorios, ambas de alto impacto y esfuerzo bajo o medio.

## Conclusión

La transformación hacia el estado TO-BE no requiere reemplazar las herramientas existentes, sino conectarlas mediante automatizaciones y APIs ya viables en el ecosistema institucional. El cuello de botella central es la ausencia de integración, no la falta de tecnología.

---

*Referencia principal: TOGAF Standard v10 · The Open Group (2022)*