# SVDI — propuesta de implementación gradual

**Borrador de diseño, 27 de noviembre de 2026.** Esta propuesta desarrolla el descubrimiento autorizado y conserva el modelo ACCLAM V3.0. No declara implementación, aprobación institucional ni publicación. Las referencias a objetivos indican correspondencia de alcance; su estado permanece exclusivamente en Launch Quest.

## 1. Reutilizar el modelo canónico

| Necesidad | Entidades que se propone reutilizar |
|---|---|
| Personas e instituciones | `People`, `Organizations`, `EntityRegistry` |
| Afiliación | `PersonOrganizationRelationships` |
| Relaciones entre entidades | `ContextLinks` y vocabularios controlados |
| Seguimiento e historia | `OperationalTasks`, `TimelineEvents` |
| Evidencia y consentimiento | `Documents`, `DocumentVersions`, `ConsentRecords` |
| Actividades y resultados | `Programs`, `InstitutionalActivities`, `ActivityContributions`, `ImpactMetrics` |
| Convenios y recursos | `Agreements`, `Donations`, `FinancialTransactions`, `FundingAllocations` |
| Autoridad y continuidad | `OrganizationalRoles`, `Appointments`, `AuthorityGrants`, `AccessAssignments` |

Esta reutilización evita duplicar maestros bajo nombres como «Instituciones» o «ContactosInstitucionales». `Cases` conserva su propósito de cumplimiento, incidentes y excepciones; no se convierte en una cartera de oportunidades comerciales.

## 2. Separar afiliación, presentación y responsabilidad

Una afiliación relaciona a una persona con una organización. Una presentación expresa que alguien puede acercar a ACCLAM a otra persona para un propósito. La responsabilidad institucional establece quién atiende el expediente y lo entrega durante un relevo. Ninguna de estas relaciones implica automáticamente las otras.

`ContextLinks` es candidato para enlazar al integrante que presenta con la persona externa. El enlace por sí solo no acredita autorización, vigencia o condiciones para contactar. Falta resolver de manera estructurada quién autoriza la presentación, para qué propósito, cuándo se confirmó, qué restricciones tiene y cómo se retira o cambia.

La decisión debe revisar vocabulario, dirección del vínculo, tipos de entidad y almacenamiento de esos metadatos. Los datos necesarios para filtrar, verificar o revocar permisos no deben quedar únicamente en notas libres. Se conservará la contribución histórica del enlace aunque cambie la persona responsable.

## 3. Recibir información incompleta sin fabricar identidades

El censo voluntario puede preguntar: quién aporta el vínculo; institución y sector; relación existente; persona o área de contacto; último contacto aproximado; colaboración posible; forma autorizada de avanzar; restricciones y siguiente paso. Debe permitir «por confirmar» y «prefiero presentar primero».

Para el piloto se evaluará un formulario existente con recepción privada y revisión manual. Si no permite el acceso, la trazabilidad o los metadatos necesarios, se propondrá una extensión pequeña y controlada de recepción. **La decisión permanece pendiente.** No se importa automáticamente una respuesta al maestro de personas.

La revisión debe buscar duplicados, confirmar propósito y procedencia, separar datos reportados de verificados y asignar una próxima acción. Un área institucional puede registrarse como pista antes de conocer a su titular. No se inventan correos ni se relajan requeridos de `People` para completar una ficha. El aviso aplicable y la versión del formulario deben acompañar la recepción; aportar un vínculo no autoriza mensajes en nombre de otra persona.

## 4. Oportunidades y dinero

Una oportunidad requiere una necesidad concreta, contraparte identificable y siguiente paso. Un contacto aislado no representa ingreso potencial cuantificable. Las etapas propuestas son: identificada, calificada, en preparación, presentada, en negociación, formalizada, en pausa y cerrada sin acuerdo.

La extensión candidata mínima es **`FundingOpportunities`**, sujeta a revisión de cambio y ajuste de alcance. El diseño deberá definir referencias a institución, vínculo y responsable; etapa; monto y moneda cuando procedan; fecha límite; próxima acción; fuente; documento de propuesta y eventual convenio. Son requisitos por resolver, no campos aprobados ni un esquema listo para crear.

El modelo conservará por separado:

- Monto propuesto o solicitado, con la versión que lo sustenta.
- Compromiso formalizado, con sus condiciones y obligaciones.
- Efectivo recibido y conciliado por Tesorería.
- Apoyos en especie, valoración y restricciones de uso.

Un ingreso bruto no equivale al recurso disponible para expansión: deben considerarse costos y compromisos. Una misma aportación no se suma varias veces por aparecer en transacciones, donaciones y asignaciones. `FinancialTransactions` continúa como índice operativo; el sistema contable externo conserva la función de libro contable.

## 5. Operación, acceso y pantalla mínima

El piloto necesita responsable de vinculación y suplencia dentro de las facultades vigentes. La integrante que aporta consulta sus respuestas y seguimiento permitido; la persona responsable gestiona expedientes asignados; Tesorería concilia recursos; las autoridades correspondientes deciden según sus atribuciones. Un privilegio técnico no concede autoridad financiera o de representación.

La implementación posterior deberá resolver identidad en servidor, validar acción, expediente, campo y estado, y devolver solo datos pertinentes. Los cambios materiales tendrán actor, fecha y evidencia proporcional. Las pruebas abarcarán acceso directo por API, persona ajena, rol equivocado, revocación y nombramiento vencido. Las reglas aplicables de conflictos y revisión independiente se reutilizan; esta propuesta no crea una nueva cadena general de aprobaciones.

La pantalla priorizará una tabla con institución, enlace de ACCLAM, responsable, siguiente paso, fecha y bloqueo. Añadirá oportunidades por etapa, decisiones pendientes y vistas separadas de propuestas, compromisos y cobros. La ficha institucional mostrará afiliaciones, presentaciones y acontecimientos pertinentes. Un mapa de red puede esperar; primero debe resolverse el trabajo semanal.

Un expediente privado no acredita una alianza pública ni autoriza el uso de un logotipo. El contenido público sigue el proceso editorial existente y su autorización específica.

## 6. Paquetes propuestos y objetivos relacionados

| Paquete | Objetivos existentes de referencia | Resultado esperado de la etapa |
|---|---|---|
| Conciliar entorno y fuentes | `ACA-WIX-INVENTORY` | Inventario fechado con límites de lo inspeccionado. |
| Definir censo e identidad | `ACA-FLOW-01-DESIGN`; `ACA-CMS-002-PREP`; `ACA-CMS-004-PREP`; `ACA-CMS-005-PREP` | Mapeo, duplicados, incompletos y reglas de presentación. |
| Resolver acceso y autoridad | `ACA-SEC-PLAN`; `ACA-FLOW-04-DESIGN`; `ACA-BACKEND`; `ACA-BACKEND-TEST` | Matriz y comportamiento verificable por actor y alcance. |
| Definir seguimiento | `ACA-FLOW-05-DESIGN`; `ACA-FLOW-12-DESIGN` | Tareas e historia relacionadas con evidencia. |
| Revisar oportunidades | `ACA-FLOW-11-DESIGN` | Decisión de cambio acotado y separación financiera. |
| Integrar vistas pertinentes | `ACA-PAGE-12-BUILD`; `ACA-PAGE-13-BUILD`; `ACA-PAGE-14-BUILD`, con sus objetivos TEST y REVIEW correspondientes | Vistas ejecutiva, de decisiones y financiera dentro del alcance acordado. |
| Ensayar relevo | `ACA-FLOW-03-DESIGN`; `ACA-FLOW-03-TEST` | Transferencia del expediente y ajuste de acceso. |

Una capacidad adicional debe describirse como cambio antes de incorporarse al registro. Esta tabla no altera dependencias ni sustituye pruebas o revisiones de los objetivos existentes.

## 7. Piloto y criterios de aceptación

Se propone un piloto de hasta 90 días, ajustable a capacidad: primero probar el censo y depurar vínculos; después preparar presentaciones y propuestas concretas; finalmente evaluar acuerdos, cobros, costos y continuidad. Una revisión semanal breve debe resolver próximos pasos; el resumen mensual debe explicar resultados y esfuerzo, no solo cantidad de contactos.

El piloto será evaluable cuando una institución pueda localizarse sin duplicados, la presentación tenga propósito y condiciones, una oportunidad activa tenga responsable y fecha, los datos incompletos permanezcan identificados y las cifras financieras no se dupliquen. También debe probarse que una persona sin permiso no accede al expediente y que un relevo conserva su historia. Ninguno de esos resultados se presume por la creación de colecciones.

## 8. Verificación y conservación del proyecto

Esta entrega conserva el registro, inventario de IDs, proyecciones, recibos y checkpoints. La evidencia operativa se incorpora por el procedimiento habitual cuando pueda verificarse con su alcance real. No se ejecutan migraciones de inicialización para regenerar el registro.

Antes de un commit, ejecutar desde la raíz del repositorio:

```text
python work/launch-quest/scripts/verify_repository.py
python work/launch-quest/scripts/quest.py verify-copy
python work/launch-quest/scripts/test_quest.py
```

La validación estricta mediante `quest.py validate` requiere las dependencias privadas correspondientes. Una verificación de copia no equivale a validación completa de evidencia. No deben modificarse verificadores, hashes o recibos para omitir dependencias; los resultados parciales conservan sus límites explícitos.
