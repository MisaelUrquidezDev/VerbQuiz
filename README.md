<p align="right"><a href="README.en.md"><kbd>English</kbd></a></p>

# VerbQuiz: entrenador interactivo de verbos en inglés

Aplicación web educativa para practicar la conjugación de verbos en inglés en sus tres formas principales: *present* (forma base), *past simple* y *past participle*.

## Resumen

VerbQuiz presenta un verbo en español y solicita al estudiante escribir sus tres formas en inglés, una a la vez. A diferencia de un ejercicio de opción múltiple, este formato exige recordar activamente cada respuesta. La aplicación ofrece retroalimentación inmediata, explicaciones por verbo y la posibilidad de repasar los errores al terminar la sesión.

## Objetivos

- Reforzar la memorización de verbos regulares e irregulares mediante recuerdo activo.
- Proporcionar retroalimentación inmediata en cada paso.
- Permitir un estudio autónomo, adaptado al tiempo y nivel del estudiante.
- Aplicar fundamentos de desarrollo web sin depender de frameworks.

## Características

- **Banco de 198 verbos:** 65 irregulares y 133 regulares, cada uno con una nota explicativa.
- **Seis modos de práctica:** en orden, aleatorio, solo irregulares, solo regulares, 25 al azar y 50 al azar.
- **Validación flexible:** ignora mayúsculas y espacios sobrantes, y acepta variantes como *got* o *gotten*.
- **Sistema de pistas:** consejos gramaticales según la forma que se está respondiendo, con opción de revelar la respuesta.
- **Seguimiento de la sesión:** progreso, aciertos, errores y racha.
- **Repaso de errores:** genera una nueva sesión con los verbos fallados o saltados.
- **Interfaz adaptable:** diseño para escritorio y móvil, con animaciones de apoyo.

## Tecnologías

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura de las pantallas |
| CSS3 | Diseño adaptable, variables y animaciones |
| JavaScript (ES6+) | Lógica del cuestionario y manejo del DOM |
| Google Fonts | Tipografías Nunito y JetBrains Mono |

## Instalación y ejecución

No requiere dependencias ni proceso de compilación.

```bash
git clone https://github.com/misaelcuentuauwu-source/ingles_practice.git
cd ingles_practice
```

Abra `index.html` en un navegador moderno. La conexión a internet solo se necesita para cargar las tipografías.

## Uso

1. Seleccione un modo de práctica y presione **¡Comenzar!**
2. Escriba la forma solicitada y presione <kbd>Enter</kbd>.
3. Revise la retroalimentación y continúe con el siguiente verbo.
4. Al finalizar, consulte sus resultados o practique los errores.

| Atajo (en los campos de respuesta) | Acción |
|---|---|
| <kbd>Enter</kbd> | Comprobar la respuesta |
| <kbd>Shift</kbd> + <kbd>Enter</kbd> | Saltar el verbo |

## Estructura del proyecto

```
ingles_practice/
├── index.html   # Interfaz, banco de verbos y lógica
├── style.css    # Estilos y animaciones
├── README.md    # Documentación (español)
└── README.en.md # Documentación (inglés)
```

## Limitaciones y trabajo futuro

- El progreso no se conserva al recargar la página; podría guardarse con `localStorage`.
- Revelar una respuesta todavía no penaliza la puntuación.
- El orden aleatorio podría mejorarse con el algoritmo Fisher-Yates.
- El banco de verbos y la lógica podrían separarse en archivos `.js` independientes.
- Se podría incorporar repetición espaciada para priorizar los verbos difíciles.

## Autor

**Misael Urquidez Arredondo**
