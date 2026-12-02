# Apps Educativas Interactivas — Integra-TE / Grupo Educare

Una sola página web con 8 apps interactivas para primaria, secundaria y preparatoria:

**Ciencias**
1. Sistema solar interactivo — planetas, datos y comparador de tamaño y distancia
2. Cuerpo humano interactivo — sistemas, órganos, funciones y quiz
3. Laboratorio virtual de química y física — pH, circuitos y fuerzas

**Matemáticas y lenguaje**
4. Laboratorio de matemáticas — fracciones, ecuaciones y geometría
5. Juego de ortografía y vocabulario en inglés — 3 niveles por grado

**Otros productos**
6. Simulador de emprendimiento — costos, precio, ganancia y punto de equilibrio
7. Programación por bloques estilo Robotopia — laberinto con robot
8. Simulador Nimbus GED — práctica por materia (Matemáticas, Lectura, Ciencias, Estudios Sociales)

En español, responsivo, un solo archivo HTML sin dependencias. Abre `index.html` en el navegador o visita la versión desplegada en Vercel.

## Control de acceso

La plataforma pide usuario y contraseña antes de mostrar las apps. El acceso se valida contra una tabla de profesores registrados.

- Cuentas de prueba: administrador `admin` / `Admin123` y profesora demo `demo` / `Demo123`.
- El administrador puede agregar y eliminar profesores desde el panel "Gestionar profesores", y exportar la tabla en JSON.
- En esta versión la tabla se guarda en el navegador de cada equipo (localStorage). Para una base de datos central en servidor, con contraseñas protegidas y válida en todos los colegios, se necesita conectar la plataforma a Supabase o Firebase.

## Cuerpo humano que baila

La app de Cuerpo Humano incluye el personaje anatómico bailando (animación con botón para pausar), un globo que explica cada sistema y cada parte al tocarla (corazón, pulmones, cerebro, cráneo, fémur, músculos, estómago e intestinos), y un quiz de 3 preguntas por sistema.
