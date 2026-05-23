# Taller 7: Integración de Vistas de Arquitectura
## Sistema de Gestión de Encuestas Académicas — Universidad de La Sabana
 
**Curso:** AREM — Arquitectura Empresarial  
**Universidad:** Universidad de La Sabana  
**Año:** 2025
 
---
 
## 1. Introducción
 
El presente documento integra todas las vistas arquitectónicas desarrolladas a lo largo del curso.
 
Las cinco vistas integradas son: **Negocio, Información, Aplicaciones, Infraestructura y Seguridad**. Se identifican las vistas, se analizan y se clarifica su relación tanto para el cliente como en el escenario base de FarmApp.
 
---
 
## 2. Caso Base de Referencia: FarmApp
 
### 2.1 Descripción del sistema
 
FarmApp es una cadena nacional de farmacias con e-commerce integrado a su red de puntos físicos. La plataforma permite a los clientes realizar pedidos de medicamentos, consultar disponibilidad, recibir recomendaciones personalizadas y hacer pagos digitales. Internamente se sincronizan sistemas como el POS, el CRM, el inventario y el sistema de logística de entrega.
 
### 2.2 Vistas integradas de FarmApp
 

### 2.3 Cómo se conectan las vistas en FarmApp
#### tabla 1 (Contenido de cada capa)
| Capa | Contiene |
|---|---|
| **V1 · Negocio** | Contiene los procesos y capacidades que FarmApp ofrece al cliente y al negocio: Compra en línea, Prescripción médica, Despacho y entrega, Promociones personalizadas y Pago digital. Representa el QUÉ hace el negocio. |
| **V2 · Información** | Contiene las entidades de datos que el negocio manipula: Cliente, Producto/Medicamento, Pedido, Descuento/Promoción, Historial de compra e Inventario. Representa el CON QUÉ datos opera el sistema. |
| **V3 · Aplicaciones** | Contiene los sistemas de software que ejecutan los procesos: App móvil, Plataforma e-commerce (web), Sistema POS(point of sale), CRM(gestor de relaciones con el cliente) de clientes, Sistema de logística y Motor de recomendaciones. Representa el CÓMO se ejecutan los procesos. |
| **V4 · Infraestructura** | Contiene los componentes físicos y cloud que soportan las aplicaciones: Servidores regionales, Nube híbrida (AWS/Azure), BD replicada multi-región, CDN(content delivery network) para app/web y Red de entrega logística. Representa el DÓNDE corren las aplicaciones. |
| **V5 · Seguridad** | Contiene los controles y marcos normativos que protegen el sistema: Control de acceso por rol, Cifrado de datos personales, Monitoreo de fraude, PCI-DSS(Estándar de Seguridad de Datos para la Industria de Tarjetas de Pago), Ley 1581(Ley colombiana de Protección de Datos Personales) y Habeas Data( garantiza a cada persona el control sobre su información personal) histórico de compra. Representa el BAJO QUÉ restricciones opera todo el sistema. |

#### tabla 2 ( Relaciones entre capas)
| Relación | Justificación |
|---|---|
| **V1 → V2** | Los procesos de negocio generan y consumen entidades de datos. La compra en línea crea un Pedido; el despacho descuenta Inventario; las promociones leen el Historial de compra del Cliente. Sin las entidades de V2, los procesos de V1 no tienen materia prima sobre qué operar. |
| **V2 → V1** | Las entidades de datos retroalimentan al negocio. El estado de un Pedido determina si el proceso de Despacho puede continuar; la disponibilidad en Inventario habilita o bloquea una Compra en línea; el Historial de compra activa el proceso de Promociones personalizadas. |
| **V2 → V3** | Las aplicaciones son las responsables de persistir, consultar y transformar las entidades. El CRM es dueño de la entidad Cliente; el POS escribe en Inventario y Pedido; el Motor de recomendaciones lee Historial de compra para generar Descuentos. Sin las aplicaciones de V3, los datos de V2 no tienen sistema que los gestione. |
| **V3 → V2** | Las aplicaciones escriben y actualizan las entidades de datos en tiempo real. La App móvil crea Pedidos; el POS actualiza Inventario tras cada venta física; el Motor de recomendaciones genera nuevas entidades de Descuento/Promoción. Las aplicaciones son la fuente de cambio sobre los datos. |
| **V3 → V4** | Las aplicaciones requieren infraestructura para desplegarse y ejecutarse. La App móvil y el e-commerce se sirven desde el CDN y corren en la Nube híbrida; el POS opera en Servidores regionales; el CRM y el Motor de recomendaciones consumen la BD replicada multi-región. Sin V4, las aplicaciones de V3 no tienen dónde correr. |
| **V4 → V3** | La infraestructura condiciona el comportamiento de las aplicaciones. La latencia de los Servidores regionales afecta la velocidad del POS; la disponibilidad de la BD replicada determina si el CRM puede consultar datos en tiempo real; el CDN define la experiencia de carga de la App móvil y el e-commerce. |
| **V4 → V5** | La infraestructura expone superficies de ataque que deben ser cubiertas por controles de seguridad. La BD replicada multi-región expone datos personales que requieren cifrado; la Nube híbrida expone accesos que requieren control por rol; el CDN expone tráfico que debe ser monitoreado para detectar fraude. |
| **V5 → V4** | Los controles de seguridad imponen configuraciones obligatorias sobre la infraestructura. PCI-DSS exige segmentación de red y logs de auditoría en servidores y nube; la Ley 1581 obliga a configurar políticas de retención y eliminación en la BD replicada; el Monitoreo de fraude despliega agentes WAF/SIEM dentro de la Nube híbrida y el CDN; el Cifrado de datos personales determina qué algoritmos y certificados se instalan en la infraestructura. |
 
## 3. Integración de Vistas: Cliente Real (Unisabana)

#### tabla 1 (Contenido de cada capa)
| Capa | Detalle |
|---|---|
| **V1 · Negocio** | El proceso central es el ciclo de gestión de encuestas académicas: recolección de encuestas de percepción, distribución de informes personalizados por programa, seguimiento del estado de respuesta y envío de recordatorios a profesores. El objetivo estratégico es soportar la acreditación institucional. Los actores son: Proveedor (SaaS externo), Directiva/Johanna (coordinadora), Director de Programa (receptor) y Profesores de planta y cátedra (encuestados). El flujo AS-IS es: el Proveedor genera un reporte consolidado → Johanna lo recibe, filtra manualmente por programa, crea un Excel individual y lo envía → ciclo repetido N veces → el Director recibe su informe, sin cierre formal del proceso. Entregable: Diagrama de flujo con swimlanes en Draw.io (3 carriles: Proveedor, Directiva, Director de Programa). |
| **V2 · Información** | El modelo de datos refleja directamente las necesidades del proceso de negocio. Las entidades identificadas son: Directiva, Reporte, Carrera, Encuesta, Profesor y la tabla intermedia Reporte_Profesor. La decisión más relevante fue no separar Profesor en dos entidades (planta y cátedra), usando en cambio el atributo discriminador Tipo, dado que ambos pertenecen a la misma carrera y reciben el mismo reporte. La tabla intermedia Reporte_Profesor resuelve la relación muchos a muchos y permite registrar la fecha de envío a cada profesor, dato crítico para la trazabilidad exigida por la Ley 1581. Entregable: ERD en notación Chen + Diagrama de Contexto de Negocio (tablas con PK/FK). |
| **V3 · Aplicaciones** | El ecosistema tecnológico comprende Microsoft 365 (Forms, Excel, Teams, SharePoint, OneDrive) más la plataforma SaaS del Proveedor externo. El problema central es que ninguna de estas aplicaciones está integrada con las demás: cada transferencia de datos requiere intervención manual de Johanna. La solución TO-BE incorpora Power BI con Row-Level Security (RLS) para que cada Director acceda únicamente a su dashboard personalizado, y Power Automate para automatizar el envío de recordatorios. Ambas herramientas ya forman parte de Microsoft 365, por lo que no requieren nuevas adquisiciones. Entregable: Mapa de infraestructura (4 zonas) + DataModel Power BI + Guía de implementación. |
| **V4 · Infraestructura** | La infraestructura es híbrida: el ecosistema Microsoft 365 corre en Azure (cloud), mientras que la base de datos del Proveedor es externa al control institucional. Esta división es el origen del cuello de botella CB-04 (sin integración entre sistemas), ya que la institución no puede automatizar flujos que involucren un sistema externo sin un acuerdo técnico con el proveedor. Los componentes clave son: plataforma SaaS del Proveedor, Microsoft 365 en Azure, Azure Active Directory para gestión de identidades, SharePoint/OneDrive para almacenamiento, y Power BI Service como componente TO-BE para la distribución automatizada. Entregable: Mapa de infraestructura tecnológica (fondo oscuro, 4 zonas: Proveedor, Directiva, Canal, Receptores). |
| **V5 · Seguridad** | El análisis STRIDE identificó seis amenazas sobre el proceso. Las tres de riesgo alto (U1 Spoofing, U2 Tampering, U4 Information Disclosure) comparten la misma causa raíz: ausencia de controles de acceso adecuados y transferencias de datos por canales inseguros. El checklist de cumplimiento normativo (Ley 1581 de 2012 e ISO/IEC 27001) reveló que 14 de 20 criterios no se cumplen, con brechas críticas en consentimiento informado, derechos ARCO del titular y gestión de incidentes. Entregable: Análisis STRIDE (U1-U6) + Checklist de cumplimiento normativo (20 criterios) + Plan de acción priorizado. |


#### tabla 2 ( Relaciones entre capas)


| Relación | Justificación |
|---|---|
| **V1 → V2** | El proceso de distribución por programa exige que el dato Reporte esté vinculado a una Carrera (relación 1:1) y a múltiples Profesores (relación N:M). Sin este proceso de negocio, la tabla intermedia Reporte_Profesor no tendría razón de existir. El negocio define qué entidades de datos son necesarias y con qué estructura. |
| **V1 → V3** | Cada paso del proceso de negocio debería estar soportado por al menos una aplicación. El paso “filtrar datos manualmente” del flujo AS-IS no tiene ninguna aplicación que lo soporte, lo que genera los cuellos de botella CB-01 y CB-02 identificados en el diagnóstico técnico. El negocio expone las brechas de automatización en las aplicaciones. |
| **V2 → V3** | La entidad Reporte es generada por el Proveedor (aplicación SaaS), procesada manualmente en Excel (aplicación ofimática) y consultada en SharePoint (aplicación de almacenamiento). Cada aplicación opera sobre una o más entidades del modelo de datos. Las entidades de información determinan qué aplicaciones deben intervenir en el flujo. |
| **V2 → V5** | La entidad Profesor contiene datos personales de docentes, lo que genera directamente la amenaza U4 (Information Disclosure) y justifica la implementación de RBAC y anonimización antes del envío al proveedor. La naturaleza de los datos almacenados determina qué controles de seguridad deben activarse. |
| **V3 → V4** | Power BI como aplicación TO-BE requiere Power BI Service en Azure y Azure Active Directory para la autenticación con Row-Level Security. La infraestructura determina qué aplicaciones pueden correr y con qué nivel de rendimiento y seguridad. Sin los componentes de infraestructura adecuados, la solución propuesta en V3 no puede implementarse. |
| **V4 → V5** | SharePoint como componente de infraestructura requiere RBAC granular (amenaza U6), MFA obligatorio (amenaza U1) y Purview Audit activo (amenaza U3). Los controles de seguridad se asignan a componentes de infraestructura específicos, no al sistema en abstracto. La infraestructura expone las superficies que la seguridad debe cubrir. |
| **V5 → V1** | La Ley 1581 exige que el proceso de distribución incluya un aviso de privacidad y garantice que cada Director acceda únicamente a los datos de su programa. Los requisitos normativos de seguridad dan forma y restringen el diseño de los procesos de negocio, cerrando el ciclo entre todas las vistas. |

### 3.1 Hallazgo transversal
 
La brecha más importante identificada al integrar las cinco vistas es que el proceso de negocio tiene pasos que no cuentan con soporte en la vista de aplicaciones, y que las aplicaciones no están integradas a nivel de infraestructura. Esta doble brecha es la causa raíz de todos los problemas identificados a lo largo del proyecto: ineficiencia operativa, amenazas de seguridad e incumplimiento normativo.
 
---
 
## 4. Decisiones Arquitectónicas Clave
 
| # | Decisión | Vistas afectadas | Justificación |
|---|---|---|---|
| D01 | Tres carriles en el diagrama de flujo (no incluir Profesores) | Negocio · Aplicaciones | Mantiene el foco en el proceso de distribución, no en el llenado de la encuesta |
| D02 | Atributo Tipo en Profesor (no dos entidades separadas) | Información · Negocio | Un único reporte cubre planta y cátedra sin redundancia estructural |
| D03 | Power BI con RLS reemplaza el Excel individual | Aplicaciones · Infraestructura · Seguridad | Elimina CB-01 a CB-05 sin cambiar la tecnología base del ecosistema M365 |
| D04 | Automatización en el Proveedor, no en Johanna | Negocio · Aplicaciones · Infraestructura | Resolver el problema en el origen elimina el punto único de falla |
| D05 | RBAC + MFA como controles coordinados | Seguridad · Infraestructura | U1, U4 y U6 comparten la misma causa raíz; resolverlos juntos es más eficiente |
| D06 | Proveedor excluido del ERD | Información · Negocio | Es origen externo del dato, no actor que gestione datos dentro del sistema institucional |
 
---
 
## 5. Reflexión Crítica sobre la Coherencia de la Arquitectura
 
### 5.1 Fortaleza — Las cinco vistas son coherentes entre sí
 
Cada decisión tomada en una vista tiene correspondencia directa en las demás. El atributo Tipo en la vista de información responde al proceso de negocio. La amenaza U4 en seguridad surge directamente de la entidad Profesor en información. El cuello de botella CB-01 en infraestructura es consecuencia de que la aplicación del Proveedor no tiene la funcionalidad requerida por el proceso de negocio. No existen contradicciones entre capas: la arquitectura es interna y lógicamente consistente.
 
### 5.2 Debilidad — La arquitectura AS-IS tiene una brecha sistémica
 
La causa raíz de la mayoría de los problemas identificados (cinco cuellos de botella, seis debilidades técnicas, seis amenazas STRIDE y 14 criterios sin cumplir en Ley 1581) es una sola: las aplicaciones existentes no están integradas entre sí. La arquitectura fue construida por acumulación de herramientas disponibles, no por diseño deliberado. Esto es característico de procesos que surgieron como soluciones informales y nunca fueron formalizados como sistemas.
 
### 5.3 Oportunidad — El TO-BE no requiere cambiar la tecnología, solo integrarla
 
La arquitectura objetivo no plantea reemplazar ninguna herramienta existente. Power BI, Power Automate, Azure AD y SharePoint ya forman parte del ecosistema Microsoft 365 que la universidad usa. La transformación es de configuración e integración, no de adquisición. Esto reduce significativamente el costo y el riesgo, y hace la solución especialmente viable para una institución educativa.
 
### 5.4 Tensión no resuelta — Dependencia del Proveedor externo
 
La arquitectura TO-BE traslada la segmentación al Proveedor, lo que incrementa la dependencia en un sistema externo sobre el que la institución no tiene control total. Esta tensión entre eficiencia operativa y soberanía del dato no fue completamente resuelta y requiere un acuerdo contractual sólido que incluya garantías técnicas y de seguridad de la información como mitigación complementaria.
 
---
 
## 6. Ejemplos Reales de Documentación de Vistas en Organizaciones Similares
 
### 6.1 TOGAF en universidades — Universidad de Stanford
 
Stanford aplica el marco TOGAF para documentar la arquitectura de su ecosistema tecnológico universitario. En su modelo, la vista de negocio incluye procesos académicos (matrícula, evaluación, graduación), la vista de información modela las entidades estudiante, curso, calificación y credencial, y la vista de aplicaciones describe el Student Information System (SIS) integrado con el Learning Management System (LMS). La lección aplicable al caso de Unisabana es que incluso procesos aparentemente simples como la distribución de informes se benefician de un modelo de datos formal que soporte la automatización.
 
### 6.2 Arquitectura de datos en instituciones colombianas — MinTIC
 
El Ministerio de TIC de Colombia, a través del Marco de Referencia de Arquitectura Empresarial para el sector público, establece que todas las entidades que recolectan datos personales deben documentar las vistas de información y seguridad de forma integrada. Este marco, aplicable indirectamente a universidades que reportan al Estado, exige que la vista de seguridad sea trazable hasta los datos personales identificados en la vista de información, exactamente la relación que se documentó entre la entidad Profesor (información) y la amenaza U4 (seguridad).
 
### 6.3 Caso similar en sector educativo — Integración de LMS y CRM en universidades latinoamericanas
 
Universidades como el Tecnológico de Monterrey han documentado la integración de su LMS (Blackboard/Canvas) con sistemas de CRM académico para el seguimiento de estudiantes. La lección más relevante para Unisabana es la estrategia de RLS (Row-Level Security) en dashboards de Power BI: asignar vistas personalizadas por coordinador académico es una práctica estándar en instituciones que han migrado de reportes Excel individuales a dashboards centralizados.
 
---
 
## Referencias
 
Chen, P. P.-S. (1976). The entity-relationship model — Toward a unified view of data. *ACM Transactions on Database Systems, 1*(1), 9–36. https://doi.org/10.1145/320434.320440
 
Ministerio de Tecnologías de la Información y las Comunicaciones de Colombia. (2022). *Marco de Referencia de Arquitectura Empresarial*. https://www.mintic.gov.co/arquitecturati/630/w3-channel.html
 
The Open Group. (2022). *TOGAF Standard, Version 10*. https://www.opengroup.org/togaf
 
Microsoft. (2025). *Row-level security (RLS) with Power BI*. https://learn.microsoft.com/power-bi/enterprise/service-admin-rls
 
Superintendencia de Industria y Comercio. (2025). *ABC del Proyecto de Ley de Protección de Datos Personales en Colombia*. https://sedeelectronica.sic.gov.co
 
Anthropic. (2025). *Claude* (claude-sonnet-4-6) [Large language model]. https://claude.ai
 
---
 
*Este documento hace parte de la entrega del Taller 7 del curso AREM (Arquitectura Empresarial) — Universidad de La Sabana.*