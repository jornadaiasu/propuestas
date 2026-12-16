# IA soberana con hardware asequible: lecciones de un laboratorio autoalojado con gobernanza integrada

**Tipo:** Charla (15-20 minutos)

**Autoría**:

* Jose Carlos Navarro Palomino (Universidad de Salamanca, doctorando en Formación en la Sociedad del Conocimiento)

## Resumen

Muchos grupos de investigación y departamentos quieren usar modelos de lenguaje sin enviar sus datos a terceros, pero no disponen de un centro de cálculo. Esta charla presenta la experiencia de montar y operar un laboratorio de IA autoalojado con dos GPU de consumo de 16 GB y software abierto. Se explica la arquitectura, las decisiones que hubo que rectificar y qué partes se pueden trasladar a un entorno universitario.

La charla defiende que alojar el modelo es solo una parte de la soberanía. También hay que decidir qué datos salen, dejar registro de lo que ocurre y conservar el criterio de las personas que usan el sistema.

## Contexto, enfoque y aprendizajes que se compartirán

**Contexto.** El laboratorio es un proyecto propio, en uso desde noviembre de 2026. Funciona sobre un único servidor con Proxmox y sirve para probar modelos abiertos, agentes y mecanismos de gobernanza a pequeña escala. No es un despliegue institucional y se presentará como lo que es, un banco de pruebas.

**Enfoque.** Se recorrerá la arquitectura por capas.

1. Inferencia local, con un modelo abierto de tipo mezcla de expertos servido con vLLM y repartido entre las dos GPU.
2. Pasarela única de acceso con LiteLLM, que da entrada tanto al modelo local como a modelos comerciales.
3. Protección de datos con Presidio, que enmascara datos personales solo cuando la petición va a un modelo externo.
4. Observabilidad con Langfuse autoalojado.
5. Acceso remoto por red privada, sin abrir puertos a Internet.

**Aprendizajes.**

* Qué se puede hacer con 32 GB de memoria gráfica repartidos en dos tarjetas y dónde está el límite.
* Por qué se pasó de varios modelos en Ollama a un único modelo residente en vLLM.
* Cómo convivir con modelos comerciales sin perder el control de los datos, con reglas distintas según el destino.
* Cuánto cuesta de verdad, incluyendo el tiempo de administración, que suele quedar fuera de los presupuestos.
* Qué cambiaría para dar servicio a un grupo de investigación o a un departamento (usuarios, permisos, disponibilidad y mantenimiento).

**Cierre.** La última parte plantea una pregunta para el debate. Una universidad puede controlar sus modelos y, aun así, generar dependencia en quienes los usan. Se propondrá incluir la autonomía cognitiva de estudiantes y profesorado entre los criterios con los que se evalúa un despliegue soberano.

Todo el software descrito se puede descargar y autoalojar. No se presentará ningún producto comercial.

## Breves biografías

### Jose Carlos Navarro Palomino

Ingeniero en Informática y doctorando en la Universidad de Salamanca, donde investiga la relación entre inteligencia artificial, educación y autonomía cognitiva. Tiene más de 15 años de experiencia en modernización de sistemas en banca y seguros, y es socio cofundador y COO de Vermont Solutions. Es IEEE Senior Member, miembro de OdiseIA e implementador líder de ISO/IEC 42001. ORCID: [0009-0009-6048-7555](https://orcid.org/0009-0009-6048-7555)

## Comentarios para la organización

* Basta con proyector y el ordenador de la sala. La charla no depende de una demostración en directo.
* Si encaja mejor en el programa, se puede adaptar a charla corta de 10 minutos.
