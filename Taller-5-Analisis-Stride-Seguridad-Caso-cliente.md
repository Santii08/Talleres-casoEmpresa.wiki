# Informe de Análisis de Seguridad
## Sistema de Gestión de Encuestas Académicas — Universidad de La Sabana
 
**Metodología:** Análisis STRIDE  
**Proceso analizado:** Recolección de Encuestas de Percepción y Distribución de Informes Personalizados por Programa  
**Responsable del proceso:** Johanna A. Medina — Área de Desarrollo Estratégico  
**Curso:** AREM — Arquitectura Empresarial · Universidad de La Sabana  
**Año:** 2025
 

## 1. Introducción
 
El presente informe documenta el análisis de seguridad realizado sobre el proceso de gestión de encuestas académicas de la Universidad de La Sabana, utilizando la metodología **STRIDE** (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege). Este marco fue desarrollado por Microsoft como herramienta de modelado de amenazas y permite identificar sistemáticamente los riesgos de seguridad asociados a cada componente de un sistema de información.
 
El análisis se realizó sobre el proceso real del cliente, identificando seis amenazas concretas sobre los activos tecnológicos involucrados: el sistema de distribución de informes (SharePoint/OneDrive), el canal de transferencia con el proveedor externo, el registro del proceso, el repositorio de respuestas, el formulario Microsoft Forms y la gestión de permisos por programa. Adicionalmente, se presentan las buenas prácticas de seguridad aplicables al sector educativo colombiano.

--- 
[Analisis Stride Seguridad-Caso de cliente.xlsx](https://github.com/user-attachments/files/26153502/Analisis.Stride.Seguridad-Caso.de.cliente.xlsx)

---
## 2. Análisis STRIDE — Amenazas Identificadas
 
### 2.1 U1 — Spoofing · Sistema de Distribución de Informes (SharePoint/OneDrive)
 
**Descripción de la amenaza:** un actor malicioso suplanta la identidad de un director de programa para acceder a informes confidenciales de otro programa académico. El atacante intercepta o adivina el enlace de distribución del informe enviado por correo electrónico sin autenticación fuerte, y accede al documento como si fuera el director legítimo.
 
**Impacto:** violación de confidencialidad entre programas, incumplimiento de política institucional y exposición de datos de percepción de estudiantes y docentes.
 
**Nivel de riesgo:** **Alto** (Impacto: Alta · Probabilidad: Alta)
 
**Controles existentes:** distribución de informes por email estándar con enlaces directos sin token de sesión.
 
**Mitigación recomendada:**
- Implementar SSO institucional (Azure Active Directory) para acceder a los informes.
- Reemplazar los enlaces directos por acceso autenticado en SharePoint.
- Habilitar autenticación multifactor (MFA) para el acceso a documentos confidenciales.
 
**Responsable:** Área TI Unisabana · **Estado:** Pendiente
 
---
 
### 2.2 U2 — Tampering · Canal de Transferencia con Proveedor Externo
 
**Descripción de la amenaza:** los archivos de respuestas de encuestas enviados al proveedor externo son alterados en tránsito, modificando los datos de percepción de un programa. La transferencia se realiza por un canal sin cifrado ni firma digital, lo que permite a un intermediario modificar los datos antes de que lleguen al proveedor o antes de que regresen a Johanna.
 
**Impacto:** informes con datos falsificados generan decisiones académicas erróneas; un programa puede aparecer con percepción falsa; pérdida de integridad del proceso de acreditación.
 
**Nivel de riesgo:** **Alto** (Impacto: Media · Probabilidad: Alta)
 
**Controles existentes:** transferencia de archivos por email sin cifrado ni verificación de integridad.
 
**Mitigación recomendada:**
- Usar canales seguros (SharePoint o Teams) para todas las transferencias de archivos con el proveedor.
- Aplicar firma digital mediante hash SHA-256 a cada archivo transferido.
- Incluir cláusulas contractuales de seguridad de la información con el proveedor externo.
 
**Responsable:** Johanna A. Medina / Área TI · **Estado:** Pendiente
 
---
 
### 2.3 U3 — Repudiation · Registro del Proceso de Encuestas
 
**Descripción de la amenaza:** el proveedor externo niega haber recibido los archivos o haber alterado los datos procesados, al no existir registros de auditoría formales de las transferencias. No hay acuse de recibo formal ni hash de verificación registrado para los archivos enviados o recibidos; en caso de disputa no hay evidencia técnica disponible.
 
**Impacto:** disputas contractuales sin resolución, imposibilidad de demostrar la integridad del proceso ante la institución, decisiones académicas basadas en datos no verificados.
 
**Nivel de riesgo:** **Medio** (Impacto: Media · Probabilidad: Medio)
 
**Controles existentes:** correos informales como único registro de entrega; sin firmas digitales.
 
**Mitigación recomendada:**
- Implementar acuses de recibo firmados digitalmente para cada transferencia.
- Registrar fechas y hash SHA-256 de cada archivo enviado y recibido.
- Activar **Microsoft Purview Audit** para rastrear accesos y operaciones sobre documentos en el ecosistema Microsoft 365.
 
**Responsable:** Johanna A. Medina · **Estado:** En análisis
 
---
 
### 2.4 U4 — Information Disclosure · Repositorio de Respuestas (SharePoint)
 
**Descripción de la amenaza:** las respuestas de las encuestas contienen datos personales de estudiantes y docentes (nombres, valoraciones) que pueden quedar expuestos por permisos mal configurados en SharePoint. Un director de programa con permisos excesivos puede acceder a las respuestas de otros programas, o el proveedor externo puede retener los datos sin una política de borrado definida.
 
**Impacto:** violación de la **Ley 1581 de 2012** de Protección de Datos Personales de Colombia, exposición de datos personales de la comunidad universitaria, posibles sanciones de la Superintendencia de Industria y Comercio (SIC).
 
**Nivel de riesgo:** **Alto** (Impacto: Alta · Probabilidad: Alta)
 
**Controles existentes:** permisos de SharePoint configurados de forma general; sin política de retención ni eliminación con el proveedor.
 
**Mitigación recomendada:**
- Configurar permisos granulares en SharePoint por programa académico.
- Anonimizar las respuestas individuales antes de enviarlas al proveedor externo.
- Firmar un acuerdo de confidencialidad y política de borrado seguro con el proveedor.
- Clasificar y etiquetar los datos con **Microsoft Purview Information Protection**.
 
**Responsable:** Área TI / Johanna A. Medina · **Estado:** En análisis
 
---
 
### 2.5 U5 — Denial of Service · Microsoft Forms (Formulario de Encuestas)
 
**Descripción de la amenaza:** el envío masivo simultáneo de encuestas a toda la comunidad universitaria puede saturar Microsoft Forms o el sistema de correo institucional, impidiendo el registro de respuestas. En el período de lanzamiento, miles de usuarios acceden simultáneamente al formulario y los errores de servicio impiden el registro de respuestas.
 
**Impacto:** tasa de respuesta inferior al objetivo del 95%, pérdida de datos de percepción y retrasos con consecuencias para la acreditación institucional.
 
**Nivel de riesgo:** **Medio** (Impacto: Media · Probabilidad: Medio)
 
**Controles existentes:** envío masivo sin escalonamiento; sin configuración de alertas de capacidad.
 
**Mitigación recomendada:**
- Distribuir los envíos por grupos y fases (docentes, estudiantes, administrativos) en días distintos.
- Configurar alertas de capacidad y disponibilidad en Microsoft Forms.
- Usar **Power Automate** con manejo de errores y mecanismos de reintento automático.
 
**Responsable:** Área TI Unisabana · **Estado:** Pendiente
 
---
 
### 2.6 U6 — Elevation of Privilege · Gestión de Permisos en SharePoint (Roles por Programa)
 
**Descripción de la amenaza:** Johanna o un técnico de TI puede acceder (involuntariamente o no) a informes de todos los programas si los permisos de SharePoint no están configurados con segregación estricta de roles. Los permisos del gestor del proceso no están separados de los permisos de visualización de los directores, lo que permite ver o compartir informes de programas ajenos por error de configuración.
 
**Impacto:** un director recibe información confidencial de otro programa, conflicto de intereses, violación de la política de confidencialidad institucional de Unisabana.
 
**Nivel de riesgo:** **Medio-Alto** (Impacto: Media · Probabilidad: Medio-Alto)
 
**Controles existentes:** roles en SharePoint configurados de forma básica sin separación granular por programa.
 
**Mitigación recomendada:**
- Implementar **RBAC (Role-Based Access Control)** en SharePoint: cada director accede solo a su carpeta.
- Separar el rol de gestor (Johanna) del rol de visualizador (directores).
- Realizar revisiones periódicas de permisos en Azure Active Directory.
- Activar logs de acceso a los informes para auditoría.
 
**Responsable:** Área TI Unisabana · **Estado:** Pendiente
 
---
 
## 3. Resumen del Mapa de Amenazas
 
| ID | Componente | Tipo STRIDE | Impacto | Probabilidad | Riesgo | Estado |
|---|---|---|---|---|---|---|
| U1 | SharePoint/OneDrive | Spoofing | Alta | Alta |  Alto | Pendiente |
| U2 | Canal con Proveedor | Tampering | Media | Alta |  Alto | Pendiente |
| U3 | Registro del Proceso | Repudiation | Media | Medio | Medio | En análisis |
| U4 | Repositorio Respuestas | Information Disclosure | Alta | Alta |  Alto | En análisis |
| U5 | Microsoft Forms | Denial of Service | Media | Medio |  Medio | Pendiente |
| U6 | Permisos SharePoint | Elevation of Privilege | Media | Medio-Alto |  Medio-Alto | Pendiente |
 
**Amenazas críticas (riesgo alto):** U1, U2 y U4 requieren atención prioritaria inmediata.  
**Amenazas de atención media:** U3, U5 y U6 deben abordarse en un segundo ciclo de mitigación.
 
---
 
## 4. Marco Normativo Aplicable
 
El proceso de encuestas de la Universidad de La Sabana opera bajo el siguiente marco normativo de seguridad y protección de datos:
 
**Ley 1581 de 2012 — Protección de Datos Personales (Colombia):** aplica a todas las entidades que recolectan, almacenan o procesan datos personales en Colombia, incluyendo universidades. Las respuestas de las encuestas contienen datos personales de estudiantes y docentes, por lo que la institución es responsable de su tratamiento seguro. La SIC gestionó más de 10.000 reclamos en materia de protección de datos durante 2024 y reportó más de 35.000 quejas por presunto manejo indebido de datos personales en 2023. El incumplimiento puede implicar sanciones significativas.
 
**Proyecto de modernización de la Ley 1581 (2025):** el Gobierno Nacional radicó en agosto de 2025 un proyecto de ley estatutaria que propone aumentar las sanciones hasta el 5% de los ingresos operacionales del infractor. Esto hace urgente que la institución revise y fortalezca sus controles actuales.
 
**ISO/IEC 27001:2022:** la conformidad con la ISO/IEC 27001 implica que una organización ha implantado un sistema para gestionar los riesgos relacionados con la seguridad de los datos que posee o maneja, y que este sistema respeta todas las buenas prácticas contempladas en esta norma internacional.
 
**NIST Cybersecurity Framework:** marco complementario a ISO 27001 que proporciona un enfoque para gestionar el riesgo de ciberseguridad y está ampliamente adoptado en organizaciones de todos los tamaños.
 
---
 
## 5. Buenas Prácticas de Seguridad Aplicadas al Sector Educativo
 
### 5.1 Control de Acceso y Gestión de Identidades
 
La implementación de **Single Sign-On (SSO)** mediante Azure Active Directory y la **autenticación multifactor (MFA)** son las prácticas más críticas para el contexto de Unisabana. En entornos universitarios, donde múltiples actores (directores, profesores, administrativos) acceden a sistemas compartidos, la gestión granular de identidades es fundamental para prevenir amenazas de tipo Spoofing y Elevation of Privilege como las identificadas en U1 y U6.
 
El principio de **mínimo privilegio** (least privilege) establece que cada usuario debe tener acceso únicamente a los recursos que necesita para cumplir su rol. Aplicado al proceso de encuestas, esto significa que cada Director de Programa solo debe poder ver la carpeta de su programa en SharePoint, y Johanna debe tener un rol de gestor separado del rol de visualización.
 
### 5.2 Cifrado y Protección de Datos en Tránsito y en Reposo
 
En el sector educativo, los datos de percepción de estudiantes y docentes son considerados datos sensibles bajo la Ley 1581. Las buenas prácticas internacionales establecen que toda transferencia de datos sensibles debe realizarse mediante canales cifrados (TLS 1.2 o superior) y que los archivos deben protegerse mediante firma digital o hash de verificación (SHA-256) para garantizar su integridad, abordando directamente la amenaza U2.
 
Microsoft SharePoint y OneDrive cifran los datos en reposo y en tránsito de forma nativa, lo que hace más seguro su uso frente al correo electrónico convencional para la distribución de informes.
 
### 5.3 Trazabilidad y Auditoría (No Repudio)
 
Los controles de la ISO 27001 son las medidas específicas diseñadas para gestionar y mitigar los riesgos de seguridad de la información. Estas medidas no son opcionales, sino que forman la base para implementar y mantener un Sistema de Gestión de Seguridad de la Información efectivo.
 
En el contexto educativo, la trazabilidad es especialmente relevante cuando los datos se comparten con proveedores externos. Las buenas prácticas recomiendan activar los registros de auditoría nativos del ecosistema tecnológico utilizado (Microsoft Purview Audit en el caso de M365) y documentar formalmente cada transferencia de información con acuses de recibo firmados, respondiendo a la amenaza U3.
 
### 5.4 Protección de Datos Personales y Privacidad desde el Diseño
 
El principio de **Privacy by Design** (privacidad desde el diseño) establece que la protección de datos debe incorporarse en el diseño de los procesos y sistemas, no añadirse como un elemento posterior. Para el proceso de encuestas, esto implica:
 
- Anonimizar las respuestas individuales antes de compartirlas con el proveedor externo.
- Definir políticas formales de retención y borrado seguro de datos.
- Clasificar los datos según su nivel de sensibilidad antes de determinar los controles aplicables.
 
La seguridad no es solo un requisito técnico, sino un aprendizaje pedagógico que forma ciudadanía digital y resiliencia institucional. En el sector educativo, esta perspectiva es especialmente valiosa: la seguridad de la información debe ser parte de la cultura organizacional, no solo de los procesos técnicos.
 
### 5.5 Gestión de Riesgos con Terceros (Proveedores)
 
La relación con el proveedor externo del sistema de encuestas representa uno de los riesgos más relevantes identificados en el análisis. Las buenas prácticas del sector educativo recomiendan:
 
- Incluir cláusulas contractuales específicas de seguridad de la información en los contratos con proveedores.
- Exigir al proveedor la firma de un acuerdo de confidencialidad y una política de borrado seguro de datos.
- Verificar periódicamente el cumplimiento de los controles de seguridad del proveedor.
- Definir un proceso formal de transferencia de datos que incluya verificación de integridad en cada intercambio.
 
### 5.6 Disponibilidad y Continuidad del Servicio
 
Para abordar la amenaza de Denial of Service (U5), las buenas prácticas recomiendan el **escalonamiento de cargas** como estrategia central: en lugar de enviar la encuesta a toda la comunidad simultáneamente, distribuir los envíos por grupos y en diferentes días reduce significativamente el riesgo de saturación del servicio. Power Automate permite implementar esta lógica de forma automatizada con manejo de errores y reintentos.
 
### 5.7 Concientización y Cultura de Seguridad
 
El eslabón más débil ante un ataque informático es el ser humano. La concientización en seguridad de la información debe comenzar desde la alta dirección hasta el personal de menor jerarquía. En el proceso de encuestas, Johanna opera con conocimiento técnico limitado sobre los riesgos de seguridad asociados al manejo de datos personales. Una capacitación específica sobre los riesgos identificados en este análisis y sobre las buenas prácticas de manejo de información en Microsoft 365 es una medida de bajo costo y alto impacto.
 
---
 
## 6. Plan de Acción Priorizado
 
| Prioridad | Acción | Amenaza que mitiga | Responsable | Plazo sugerido |
|---|---|---|---|---|
| Alta 1 | Implementar SSO + MFA en SharePoint | U1, U6 | Área TI Unisabana | Corto (1-2 meses) |
| Alta 2 | Configurar permisos RBAC granulares por programa | U1, U6 | Área TI Unisabana | Corto (1-2 meses) |
| Alta  3 | Anonimizar datos antes de enviar al proveedor | U4 | Johanna / Área TI | Corto (1 mes) |
| Alta  4 | Firmar contrato de confidencialidad con proveedor | U2, U4 | Johanna / Jurídica | Corto (1 mes) |
| Medio 5 | Activar Microsoft Purview Audit (logs de acceso) | U3, U4, U6 | Área TI Unisabana | Medio (2-3 meses) |
| Medio  6 | Implementar hash SHA-256 para transferencias | U2, U3 | Área TI / Johanna | Medio (2-3 meses) |
| Medio  7 | Escalonar envíos de encuesta por grupos y fases | U5 | Johanna / Área TI | Corto (inmediato) |
| Medio  8 | Capacitar a Johanna en seguridad M365 | Todos | Área TI Unisabana | Corto (1 mes) |
| Bajo 9 | Documentar proceso formal de transferencia con proveedor | U2, U3 | Johanna | Medio (2-3 meses) |
 
---

## 7. Flujo de Seguridad del Proceso
 
El siguiente flujo representa el recorrido de los datos a través del proceso de gestión de encuestas, indicando en cada etapa las amenazas STRIDE asociadas y los controles de seguridad que deben aplicarse.
 
**Generación del reporte (Proveedor)** → **Transferencia a la Directiva** → **Filtrado manual por programa** → **Almacenamiento en SharePoint** → **Distribución al Director de Programa** → **Envío de recordatorios a Profesores** → **Recepción, respuesta y cierre con trazabilidad**
 
---
 
### 7.1 Justificación del Flujo de Seguridad
 
El flujo no es arbitrario — refleja directamente la estructura del proceso real levantado con Johanna y las amenazas identificadas en el análisis STRIDE. A continuación se explica por qué cada etapa queda ubicada donde está y por qué los controles se asignan en ese orden.
 
**¿Por qué el flujo inicia en el Proveedor y no en la Directiva?**

Porque el origen del dato es externo a la institución. El reporte consolidado se genera fuera del ecosistema de control de Unisabana, lo que significa que cualquier compromiso de seguridad antes de que el archivo llegue a Johanna no puede ser detectado ni corregido internamente. Por eso U2 (Tampering) y U3 (Repudiation) se ubican en las primeras dos etapas: son las amenazas más difíciles de controlar porque ocurren en la frontera entre el sistema institucional y el proveedor externo.
 
**¿Por qué SharePoint concentra tres amenazas (U1, U4, U6)?**

Porque es el único nodo del proceso donde convergen todos los actores simultáneamente: la Directiva escribe, los Directores leen y el proveedor eventualmente accede. Cuando un componente es punto de paso obligatorio para múltiples actores con distintos niveles de privilegio, la superficie de ataque se multiplica. U1 surge porque cualquiera con el enlace puede acceder sin autenticación fuerte; U4 porque los permisos generales exponen datos de un programa a otro; y U6 porque el rol de gestor de Johanna no está separado del rol de visualizador. Los tres se resuelven de forma coordinada con RBAC más MFA porque comparten la misma causa raíz: gestión de identidades y accesos insuficiente.
 
**¿Por qué el filtrado manual genera U4?**

Porque en esa etapa los datos personales de todos los programas están simultáneamente en manos de una sola persona y en un único archivo sin anonimizar. Si ese archivo se almacena sin los permisos adecuados o se envía al proveedor sin anonimización previa, cualquier acceso no autorizado expone datos de toda la comunidad universitaria. El control de anonimización se ubica precisamente aquí porque es el último momento en que la Directiva tiene control total sobre los datos antes de que pasen al almacenamiento compartido.
 
**¿Por qué U5 aparece al final del flujo y no al principio?**

Porque el Denial of Service sobre Microsoft Forms afecta la etapa de recolección de respuestas, que operativamente ocurre después de que los recordatorios son enviados. No es una amenaza sobre la distribución del informe sino sobre la disponibilidad del canal de respuesta. Se ubica al final porque su impacto se manifiesta en el cierre del ciclo: si Forms colapsa, las respuestas no se registran y el reporte que Johanna recibirá del proveedor estará incompleto, afectando todo lo que viene después.
 
¿Por qué el flujo termina con trazabilidad y no con la entrega?

Porque sin confirmación formal de recepción, el proceso no tiene cierre técnico verificable. El flujo termina con el log de acceso y la confirmación de Purview para reflejar que la entrega del informe no es el fin del proceso de seguridad: el fin es poder demostrar, ante cualquier auditoría o disputa, que cada actor recibió exactamente lo que le correspondía y nada más. Esto conecta directamente con la amenaza U3 (Repudiation) y con el cumplimiento de la Ley 1581.

---

## 8. Conclusión
 
El análisis STRIDE revela que el proceso de gestión de encuestas académicas de la Universidad de La Sabana presenta **tres amenazas de riesgo alto** (U1, U2, U4) que requieren atención inmediata, principalmente relacionadas con el control de acceso a los informes, la integridad de las transferencias con el proveedor externo y la exposición de datos personales de la comunidad universitaria.
 
La causa raíz de la mayoría de las amenazas identificadas es la misma que se evidenció en el diagnóstico técnico: la ausencia de automatización e integración entre sistemas obliga a que los datos fluyan por canales informales (correo electrónico, archivos adjuntos) que carecen de los controles de seguridad adecuados. La implementación del TO-BE propuesto —con distribución automática desde el Proveedor mediante SharePoint y Teams— no solo mejora la eficiencia operativa, sino que también reduce estructuralmente la superficie de ataque del proceso.
 
El cumplimiento de la **Ley 1581 de 2012** y la preparación ante la reforma normativa proyectada para 2025, que propone sanciones de hasta el 5% de los ingresos operacionales, hacen urgente que la institución adopte los controles recomendados en este análisis como parte de su estrategia de arquitectura empresarial.
 
---
 
## Referencias
 
Función Pública de Colombia. (2012). *Ley 1581 de 2012 — Protección de Datos Personales*. https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981
 
International Organization for Standardization. (2022). *ISO/IEC 27001:2022 — Information security management systems*. https://www.iso.org/es/norma/27001
 
Microsoft. (2025). *Microsoft Purview — Auditoría y cumplimiento en M365*. https://learn.microsoft.com/microsoft-365/compliance/microsoft-365-compliance-center
 
Superintendencia de Industria y Comercio. (2025). *ABC del Proyecto de Ley de Protección de Datos Personales en Colombia*. https://sedeelectronica.sic.gov.co/noticias/abc-del-proyecto-de-ley-de-proteccion-de-datos-personales-en-colombia
 
Superintendencia de Industria y Comercio. (2025). *Gobierno nacional impulsa reforma clave de la Ley 1581 de 2012*. https://sedeelectronica.sic.gov.co/noticias/gobierno-nacional-impulsa-reforma-clave-de-la-ley-de-proteccion-de-datos-personales-en-colombia
 
ImpactoTIC. (2025). *Protección de datos en Colombia: Leyes y Tendencias*. https://impactotic.co/ciber-seguridad/proteccion-de-datos-en-colombia/
 
InvGate. (2024). *ISO 27001: cómo implementar la norma de seguridad de la información*. https://blog.invgate.com/es/iso-27001
 
Revista Simón Rodríguez. (2025). *Educación segura en la era digital: aprendizajes desde la ISO 27002:2022*. https://revistasimonrodriguez.org/index.php/simonrodriguez/article/view/219
 
IDTY — Trust as a Service. (2025). *Mejores prácticas de seguridad de la información basado en la ISO 27001*. https://www.idty.com/es-la/mejores-practicas-de-seguridad-de-la-informacion-basado-en-la-iso-27001
 
Anthropic. (2025). *Claude* (claude-sonnet-4-6) [Large language model]. https://claude.ai