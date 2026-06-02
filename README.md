# Tarot App

Aplicación de consultas de tarot donde el usuario formula una pregunta en español y una tarotista (generada por IA) interpreta las cartas del mazo de Arcanos Mayores (sistema Rider-Waite-Smith) en relación directa a esa pregunta.

Este proyecto es parte de un proceso de aprendizaje sobre **AI Agents development**, explorando cómo definir comportamiento de agentes IA a partir de especificaciones de negocio precisas (specs con reglas, ejemplos y contra-ejemplos).

Desarrollado en el marco del **Curso de Inteligencia Artificial para Programadores**, dictado por el centro de e-Learning de la **UTN**, a cargo de **Ariel G. Garcia Traba** y **Emilio Esteban Rasic**.

---

## Contexto de negocio

El flujo de una consulta sigue estas reglas principales:

| # | Regla |
|---|-------|
| 1 | El usuario formula una pregunta antes de que se repartan las cartas. |
| 2 | La pregunta debe estar en **español** y tener **al menos dos palabras**. |
| 3 | Se reparten **3 cartas** del mazo de Arcanos Mayores sin repetición. El usuario puede solicitar una **tirada de confirmación** de 3 cartas adicionales (sin repetir las anteriores). |
| 4 | Las cartas se leen únicamente por su **valor nominal** (sin posición invertida). |
| 5 | La interpretación usa el sistema **Rider-Waite-Smith**, relacionando cada carta directamente con la pregunta formulada. |
| 6 | La tarotista usa el **historial interno** de tiradas del usuario para enriquecer interpretaciones futuras. |
| 7 | La interpretación es un texto cohesivo de **tono misterioso**, con **mínimo dos párrafos**, acompañado de las imágenes de las cartas. |
| 8 | El usuario puede iniciar una **nueva consulta** sin que la anterior interfiera. |
| 9 | El acceso está limitado por **plan**: libre (hasta 3 consultas/día) y premium (hasta 100 consultas/día). |
| 10 | El historial de lecturas es de **uso interno** del sistema; el usuario no puede revisitar lecturas pasadas. |

Las especificaciones completas, con ejemplos y contra-ejemplos, están en [`doc/specs/consulta-tarotista.md`](doc/specs/consulta-tarotista.md).

---

## Stack técnico

- **Java 25**
- **Spring Boot 4.0.6**
- **Maven** (wrapper incluido)

---

## Estructura del proyecto

```
tarot/
├── doc/
│   └── specs/
│       └── consulta-tarotista.md       # Especificaciones de negocio
├── src/
│   ├── main/
│   │   ├── java/ar/com/yamita/tarot/
│   │   │   └── TarotApplication.java   # Entry point de la aplicación
│   │   └── resources/
│   │       └── application.yaml        # Configuración de Spring Boot
│   └── test/
│       └── java/ar/com/yamita/tarot/
│           └── TarotApplicationTests.java
├── mvnw                                # Maven wrapper (Unix)
├── mvnw.cmd                            # Maven wrapper (Windows)
├── pom.xml                             # Dependencias y configuración del build
└── README.md
```

---

## Comandos útiles

```bash
# Compilar el proyecto
./mvnw compile

# Correr los tests
./mvnw test

# Levantar la aplicación
./mvnw spring-boot:run

# Generar el JAR
./mvnw package
```

---

## Referencias

- [Documentación oficial de Apache Maven](https://maven.apache.org/guides/index.html)
- [Spring Boot Maven Plugin](https://docs.spring.io/spring-boot/4.0.6/maven-plugin)
- [Spring Web](https://docs.spring.io/spring-boot/4.0.6/reference/web/servlet.html)
- [Building a RESTful Web Service](https://spring.io/guides/gs/rest-service/)
- [Building REST services with Spring](https://spring.io/guides/tutorials/rest/)
