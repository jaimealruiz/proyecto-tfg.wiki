# Diseño e Implementación del Sistema
En el presente **Trabajo de Fin de Grado** se ha desarrollado un sistema cuyo objetivo es demostrar la viabilidad de **interconectar modelos de lenguaje de gran tamaño (LLMs) con espacios de datos mediante el uso del Model Context Protocol (MCP)**. Para ello, se ha diseñado una arquitectura modular y escalable que permite a un LLM generar respuestas fundamentadas en **datos estructurados, sin acceder directamente a la base de datos**.

## 1. Arquitectura general del sistema
La arquitectura propuesta sigue una separación clara de responsabilidades, alineada con los principios del MCP. Se compone de los siguientes módulos:

- **Cliente LLM:** una interfaz interactiva en Python que permite al usuario introducir preguntas en lenguaje natural. El cliente utiliza un modelo **TinyLlama-1.1B-Chat-v1.0** para:

  - Generar una consulta SQL correspondiente a la pregunta.

  - Consultar los datos exclusivamente a través de un servidor MCP.

  - Recibir los resultados y generar una respuesta textual basada en ellos.

  - Registrar todo el flujo de ejecución en un archivo de log (logs/cliente_llm.log) para trazabilidad.

- **Servidor MCP:** implementado con FastAPI, actúa como única interfaz entre el cliente y el lago de datos. Expone herramientas (tools) accesibles mediante peticiones REST, incluyendo:

  - /tool/consulta: ejecuta una consulta SQL arbitraria sobre el espacio de datos.

  - /tool/info/productos: devuelve la lista de productos registrados en la base de datos.

  - /tool/info/fechas: proporciona el rango temporal disponible en los datos.

- **Espacio de datos:** en esta primera fase se ha utilizado una base de datos local DuckDB como implementación ligera de un lago de datos. Contiene una única tabla denominada iceberg_space.ventas, con las columnas fecha, producto, cantidad y precio. Esta tabla se utiliza para realizar pruebas controladas durante el desarrollo del sistema.

## 2. Estrategia de comunicación cliente-servidor
Uno de los aspectos fundamentales del diseño es que el cliente no accede en ningún momento directamente a la base de datos. Toda interacción se realiza a través del servidor MCP, siguiendo el siguiente flujo:

1. El cliente solicita al servidor MCP los metadatos disponibles (productos y fechas).

2. Esta información se utiliza para enriquecer el prompt del modelo de lenguaje y garantizar que las consultas generadas sean coherentes con los datos reales.

3. El modelo genera una instrucción SQL que se envía al endpoint /tool/consulta.

4. El servidor ejecuta la consulta, devuelve los resultados y el cliente genera una respuesta natural.

5. Este diseño asegura una desacoplamiento limpio entre el razonamiento del modelo y el acceso al dato, permitiendo una evolución progresiva del sistema.

## 3. Motivación de las decisiones arquitectónicas
Las decisiones tomadas responden a varios principios:

- **Separación de capas:** el modelo no conoce la estructura física de los datos, solo recibe contexto a través del protocolo MCP.

- **Escalabilidad:** el cliente LLM y el servidor MCP pueden evolucionar de forma independiente. La base de datos subyacente puede ser sustituida por Apache Iceberg, Trino o bases vectoriales sin alterar la interfaz del cliente.

- **Extensibilidad:** el sistema puede incorporar nuevas herramientas MCP como /tool/info/schema, /tool/upload, /tool/docs, etc., sin modificar el cliente.

- **Seguridad:** el cliente no manipula SQL directamente ni accede a recursos sensibles. Esto permite aplicar políticas de control, auditoría y validación desde el servidor.

## 4. Proyección futura
Aunque en esta fase inicial se utiliza un modelo LLM ligero y un lago de datos local, la arquitectura está diseñada para evolucionar hacia un sistema de tipo **RAG (Retrieval-Augmented Generation)**, en el cual:

- El servidor MCP integrará motores de búsqueda semántica y recuperación de contexto mediante embeddings vectoriales.

- El cliente solicitará contexto no solo estructurado (vía SQL), sino también semiestructurado o documental (PDF, JSON, logs).

- El modelo utilizado podrá ser sustituido por un LLM más potente alojado en GPU o mediante un servicio externo bajo control.

Con esta base, se establece un prototipo funcional que puede escalar hacia arquitecturas industriales de IA conectada a datos en entornos reales, respetando principios de interoperabilidad, seguridad y auditabilidad.