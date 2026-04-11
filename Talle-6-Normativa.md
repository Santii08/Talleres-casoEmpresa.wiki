# Taller 6: Checklist de Cumplimiento Normativo
## Sistema de Gestión de Encuestas Académicas — Universidad de La Sabana
 
**Curso:** AREM — Arquitectura Empresarial  
**Universidad:** Universidad de La Sabana  
**Año:** 2025
 
---
*Excel del caso*  

[Unisabana_Checklist_Cumplimiento.xlsx](https://github.com/user-attachments/files/26643346/Unisabana_Checklist_Cumplimiento.xlsx)

---
## Contexto
 
Este documento registra el desarrollo del Taller 6, cuyo objetivo es verificar los aspectos legales, normativos y de cumplimiento aplicables al proceso de gestión de encuestas académicas de la Universidad de La Sabana. La evaluación se realiza mediante checklists basadas en marcos normativos reconocidos, identificando brechas y formulando recomendaciones priorizadas.
 
---
 
## Descripción del Sistema
 
| Atributo | Detalle |
|---|---|
| **Sistema** | Gestión de Encuestas de Percepción Académica |
| **Tipo** | Proceso institucional híbrido (SaaS + herramientas M365) |
| **Servicios** | Recolección de encuestas, generación de reportes, distribución por programa |
| **Responsable** | Johanna A. Medina — Área de Desarrollo Estratégico |
| **Actores** | Proveedor externo, Directiva, Directores de Programa, Profesores de planta y cátedra |
| **Volumen** | Comunidad universitaria completa por período académico |
 
### Tipos de datos procesados
 
- **Datos de identidad:** nombre, cédula y cargo de docentes y estudiantes
- **Datos de percepción:** valoraciones individuales sobre programas académicos
- **Datos de autenticación:** credenciales institucionales de acceso a Microsoft 365
- **Trazabilidad:** historial de envíos, accesos a SharePoint, registros de distribución de informes
 
---
 
## Normativas Evaluadas
 
| Normativa / Estándar | Alcance |
|---|---|
| **Ley 1581 de 2012 — Habeas Data (Colombia)** | Protección de datos personales, consentimiento, derechos del titular, responsabilidad del tratante |
| **Decreto 1377 de 2013** | Reglamentación de la Ley 1581; políticas de tratamiento, aviso de privacidad |
| **ISO/IEC 27001:2022** | Gestión de seguridad de la información; controles de acceso, auditoría, cifrado, gestión de incidentes |
| **Protección contra fugas de datos** | Controles técnicos y organizativos para prevenir exfiltración de datos personales |
 
---
 
## Checklist de Cumplimiento Aplicado al Cliente Real
 
*(Ver archivo adjunto: `Unisabana_Checklist_Cumplimiento.xlsx`)*
 
El checklist evalúa 20 criterios distribuidos en 9 categorías. Cada criterio fue evaluado con base en el estado real del proceso, los hallazgos del diagnóstico técnico y el análisis STRIDE previo.
 
---
 
## Resumen Ejecutivo
 
Evaluación basada en Ley 1581 de 2012 (Habeas Data) e ISO/IEC 27001
 
| Categoría | Cumple | Parcial | No Cumple |
|---|---|---|---|
| Consentimiento Informado | 0 | 1 | 2 |
| Control de Acceso y Roles | 0 | 1 | 2 |
| Seguridad de la Información | 1 | 0 | 2 |
| Auditoría y Trazabilidad | 0 | 1 | 2 |
| Retención y Eliminación | 0 | 0 | 2 |
| Protección de Datos Sensibles | 0 | 1 | 1 |
| Gestión de Incidentes | 0 | 0 | 2 |
| Derechos del Titular | 0 | 0 | 1 |
| Transferencia Internacional | 0 | 1 | 0 |
| **TOTAL** | **1** | **5** | **14** |
 
> El proceso presenta **14 criterios sin cumplir** y solo **1 en cumplimiento total**, lo que evidencia una brecha normativa significativa, especialmente en las áreas de consentimiento informado, derechos del titular y gestión de incidentes.
 
---
 
## Análisis de Brechas Prioritarias
 
### 🔴 Brechas de Prioridad Alta
 
**1. Ausencia de aviso de privacidad y consentimiento explícito**
Las encuestas se envían masivamente sin que el docente o estudiante otorgue consentimiento explícito previo ni sea informado sobre la finalidad del tratamiento de sus datos, incumpliendo el artículo 9 de la Ley 1581 de 2012. La recomendación es incorporar un aviso de privacidad con casilla de aceptación activa al inicio del formulario Microsoft Forms antes de que el usuario pueda responder.
 
**2. Sin RBAC granular ni MFA para acceso a informes confidenciales**
SharePoint no tiene configuración de permisos por programa. Johanna accede a todos los reportes sin restricción y los enlaces de distribución no requieren autenticación fuerte. La recomendación es implementar RBAC en SharePoint por programa académico y habilitar MFA obligatorio mediante Azure Active Directory.
 
**3. Sin canal para ejercer derechos ARCO**
No existe ningún canal formal habilitado para que docentes o estudiantes ejerzan sus derechos de Acceso, Rectificación, Cancelación u Oposición sobre los datos recopilados en las encuestas, incumpliendo el artículo 8 de la Ley 1581. La recomendación es habilitar un canal institucional con respuesta garantizada en 10 días hábiles.
 
**4. Datos personales enviados al proveedor sin anonimización**
Los archivos Excel con nombres y valoraciones de docentes se envían al proveedor externo sin ningún proceso de anonimización ni cláusula contractual de borrado seguro. La recomendación es anonimizar los datos antes del envío y firmar un contrato de confidencialidad y política de borrado con el proveedor.
 
**5. Sin plan de respuesta a incidentes**
No existe un plan de respuesta ante incidentes de fuga de datos para este proceso, ni protocolo de notificación a la SIC ni a los titulares afectados. La recomendación es elaborar un plan con roles definidos, SLA de 72 horas para notificación y template de comunicación.
 
### 🟡 Brechas de Prioridad Media
 
- Logs de auditoría de Microsoft Purview no están activados ni monitoreados.
- Archivos transferidos al proveedor sin hash SHA-256 de verificación.
- No existe política de retención ni proceso de borrado seguro de datos de encuestas.
- Sin alertas automáticas ante accesos inusuales o comparticiones no autorizadas en SharePoint.
 
### 🟢 Brechas de Prioridad Baja
 
- No se ha verificado formalmente el nivel de adecuación de Microsoft 365 respecto al artículo 26 de la Ley 1581 sobre transferencia internacional de datos.
 
---
 
## Normativas Locales y Sectoriales Aplicables
 
Además de la Ley 1581 de 2012 e ISO 27001, las siguientes normativas impactan al cliente:
 
**MinTIC — Decreto 1078 de 2015 (DUR TIC):** establece lineamientos para la gestión de tecnologías de la información en entidades del sector público y privado. Aunque la Universidad de La Sabana es privada, sus procesos de acreditación y reporte a entidades del Estado deben alinearse con estos principios.
 
**Proyecto de modernización de la Ley 1581 (2025):** el Gobierno Nacional radicó en agosto de 2025 un proyecto de ley que propone aumentar las sanciones hasta el 5% de los ingresos operacionales del infractor y exige diseño de productos con protección de datos incorporada desde el origen (*Privacy by Design*). Esto hace urgente que la institución adopte los controles identificados antes de la entrada en vigencia de la reforma.
 
**Ley 1266 de 2008 — Habeas Data Financiero:** aplica de forma complementaria cuando los datos procesados incluyen información de obligaciones o estado financiero de los titulares.
 
**Resolución 2021 de 2022 del MinTIC:** establece los lineamientos para la implementación de la política de Gobierno Digital en entidades que interactúan con el Estado, relevante dado que la Universidad reporta información a entidades gubernamentales de acreditación.
 
---
 
## Recomendaciones Finales
 
La evaluación evidencia que el proceso de gestión de encuestas académicas opera actualmente con una **brecha normativa crítica**: 14 de 20 criterios evaluados no se cumplen. Sin embargo, la mayoría de las brechas son subsanables con medidas que no requieren grandes inversiones tecnológicas, dado que la institución ya cuenta con Microsoft 365 como ecosistema base.
 
Las tres acciones de mayor impacto inmediato son la implementación del aviso de privacidad en Microsoft Forms, la activación de RBAC y MFA en SharePoint mediante Azure Active Directory, y la definición de un canal formal para derechos ARCO. Estas tres medidas resuelven las brechas de mayor riesgo normativo y alinean el proceso con los requisitos mínimos de la Ley 1581 de 2012.
 
La transformación hacia el proceso TO-BE propuesto en etapas anteriores del proyecto no solo mejora la eficiencia operativa, sino que también reduce estructuralmente las brechas de cumplimiento identificadas en este taller: al automatizar la distribución de reportes y centralizar los accesos en SharePoint con permisos granulares, se abordan simultáneamente las amenazas de seguridad y los incumplimientos normativos.
 
---
 
## Referencias
 
Departamento Administrativo de la Función Pública. (2012). *Ley 1581 de 2012 — Gestor Normativo*. https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981
 
Departamento Administrativo de la Función Pública. (2013). *Decreto 1377 de 2013 — Gestor Normativo*. https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=53646
 
International Organization for Standardization. (2022). *ISO/IEC 27001:2022 — Information security management systems*. https://www.iso.org/es/norma/27001
 
Superintendencia de Industria y Comercio. (2025). *ABC del Proyecto de Ley de Protección de Datos Personales en Colombia*. https://sedeelectronica.sic.gov.co/noticias/abc-del-proyecto-de-ley-de-proteccion-de-datos-personales-en-colombia
 
Superintendencia de Industria y Comercio. (2025). *Gobierno nacional impulsa reforma clave de la Ley 1581 de 2012*. https://sedeelectronica.sic.gov.co/noticias/gobierno-nacional-impulsa-reforma-clave-de-la-ley-de-proteccion-de-datos-personales-en-colombia
 
Alcaldía Mayor de Bogotá. (2012). *Ley 1581 de 2012 — Nivel nacional*. https://www.alcaldiabogota.gov.co/sisjur/normas/Norma1.jsp?i=49981
 
Anthropic. (2025). *Claude* (claude-sonnet-4-6) [Large language model]. https://claude.ai
 
---
 
*Este documento hace parte de la entrega del Taller 6 del curso AREM (Arquitectura Empresarial) — Universidad de La Sabana.*
 