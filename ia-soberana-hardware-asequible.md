# IA soberana con hardware asequible: gobernanza y autonomía cognitiva desde un laboratorio autoalojado

**Tipo:** Charla (15-20 minutos)

**Autoría**:

* Jose Carlos Navarro Palomino (Universidad de Salamanca, doctorando en Formación en la Sociedad del Conocimiento)

## Resumen

Alojar un modelo propio es solo una parte de la soberanía. También hay que decidir qué datos salen, dejar registro de lo que ocurre y conservar el criterio de las personas que usan el sistema.

Esta charla aborda esas tres decisiones desde la experiencia de montar y operar un laboratorio de IA autoalojado, con dos GPU de consumo de 16 GB y software abierto. La arquitectura se explica de forma breve. El peso está en las reglas de gobernanza que se han integrado en ella, en lo que se puede trasladar a un grupo de investigación o a un departamento y en una pregunta que suele quedar fuera de los despliegues, cómo evitar que una IA propia genere la misma dependencia que una ajena.

## Contexto, enfoque y aprendizajes que se compartirán

**Contexto.** El laboratorio es un proyecto propio, en uso desde noviembre de 2026. Funciona sobre un único servidor con Proxmox y sirve para probar modelos abiertos, agentes y mecanismos de gobernanza a pequeña escala. No es un despliegue institucional y se presentará como lo que es, un banco de pruebas.

**Enfoque.** La charla se organiza en tres niveles de soberanía.

1. Soberanía técnica. Un modelo abierto servido con vLLM y repartido entre las dos GPU, con acceso por red privada y sin abrir puertos a Internet.
2. Soberanía sobre los datos. Una pasarela única (LiteLLM) da entrada al modelo local y a modelos comerciales, con reglas distintas según el destino. Presidio enmascara los datos personales solo cuando la petición va a un modelo externo, y Langfuse, también autoalojado, aporta la trazabilidad.
3. Soberanía cognitiva. Una universidad puede controlar sus modelos y, aun así, generar dependencia en quienes los usan. Se propondrán preguntas para incluir la autonomía de estudiantes y profesorado entre los criterios con los que se evalúa un despliegue. Esta parte es una propuesta para el debate, no un resultado medido en el laboratorio.

**Aprendizajes.**

* Cómo convivir con modelos comerciales sin perder el control de los datos.
* Qué decisiones de gobernanza conviene tomar antes de instalar nada (qué puede salir, qué se registra, quién lo consulta y durante cuánto tiempo).
* Por qué una pasarela estándar basta a pequeña escala y qué señales indican que ya no es suficiente.
* Cuánto cuesta de verdad, incluyendo el tiempo de administración, que suele quedar fuera de los presupuestos.
* Qué cambiaría para dar servicio a un grupo de investigación o a un departamento (usuarios, permisos, disponibilidad y mantenimiento).

Todo el software descrito se puede descargar y autoalojar. No se presentará ningún producto comercial.

## Breves biografías

### Jose Carlos Navarro Palomino

Ingeniero en Informática y doctorando en la Universidad de Salamanca, donde investiga la relación entre inteligencia artificial, educación y autonomía cognitiva. Tiene más de 15 años de experiencia en modernización de sistemas en banca y seguros, y es socio cofundador y COO de Vermont Solutions. Es IEEE Senior Member, miembro de OdiseIA e implementador líder de ISO/IEC 42001. ORCID: [0009-0009-6048-7555](https://orcid.org/0009-0009-6048-7555)

## Comentarios para la organización

* Basta con proyector y el ordenador de la sala. La charla no depende de una demostración en directo.
* Si encaja mejor en el programa, se puede adaptar a charla corta de 10 minutos.
