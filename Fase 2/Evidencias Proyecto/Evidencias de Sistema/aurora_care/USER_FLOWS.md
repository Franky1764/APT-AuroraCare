# AuroraCare — USER_FLOWS.md

**Flujos de usuario del MVP** · v2.0 · Diciembre 2026 · Referencia de comportamiento real de la aplicación

> **Qué cambió respecto de la v1.1**
> Esta versión describe la aplicación tal como está construida en el repositorio de desarrollo (rama principal, diciembre 2026), no el diseño previo a Figma. La numeración F1 a F11 se mantiene. Los cambios más importantes:
> - Son **15 juegos** en tres áreas (Memoria 4, Atención 3, Motricidad 8), más la actividad **Mis recuerdos**. La v1.1 hablaba de 9 juegos.
> - Hay una **selección de rol** (adulto mayor o cuidador) antes del registro.
> - Se agregan el **desafío del día con racha**, el **reporte de progreso en PDF** y los **avisos** al adulto mayor y al cuidador.
> - El vínculo QR es real: el código sirve una sola vez y vence en 10 minutos.
> - Los derechos ARCO se ejercen desde **Mis datos y privacidad**; la oposición es retirar el consentimiento de métricas.
> - La verificación de correo que describía la v1.1 **no está implementada** en la app y se retira de F1.

---

# 0. MAPA GENERAL DE FLUJOS

| Flujo | Descripción | Responsable |
| --- | --- | --- |
| **F1 – Registro adulto mayor** | Rol, cuenta, aviso de bienestar y modo de uso. | Benjamín |
| **F2 – Inicio de sesión** | Entrar con cuenta existente y recuperar contraseña. | Benjamín |
| **F3 – Modo de uso** | Elegir o cambiar entre «Jugar y ver mi progreso» y «con cuidador». | Benjamín |
| **F4 – Sesión de juego** | Elegir área y juego, autorizar métricas, elegir nivel, jugar y ver el resultado. Incluye Mis recuerdos y el desafío del día. | Benjamín, Eduardo y Daniela |
| **F5 – Respiración guiada** | Elegir duración y completar la pausa. Sin métricas. | Benjamín |
| **F6 – Ver progreso y reporte personal** | Seguimiento por área de los últimos 28 días y reporte en PDF. | Benjamín |
| **F7 – Registro del cuidador** | Rol, cuenta e inicio de sesión del cuidador. | Eduardo |
| **F8 – Vínculo QR** | El adulto mayor genera el código; el cuidador lo escanea. | Daniela y Eduardo |
| **F9 – Panel del cuidador** | Actividad, historial, calendario, resumen semanal, reporte y avisos. | Eduardo |
| **F10 – Datos y privacidad (ARCO)** | Consultar, descargar, corregir, retirar el consentimiento, borrar historial y eliminar la cuenta. | Daniela |
| **F11 – Desvinculación** | Terminar el vínculo, desde el adulto mayor o desde el cuidador. | Daniela |

---

# F1 — REGISTRO DEL ADULTO MAYOR

Cada pantalla tiene una sola acción principal, con letra grande y trato de «usted».

| # | Pantalla | Comportamiento |
| --- | --- | --- |
| 1 | **Inicio de la app** | Una pantalla de carga decide el destino según la sesión guardada: sin sesión va a Bienvenida; con sesión retoma donde corresponde. |
| 2 | **Bienvenida** | Presentación de AuroraCare. Botón para comenzar. |
| 3 | **Selección de rol** | «Soy adulto mayor» o «Soy cuidador o familiar». Quien elige cuidador sigue por F7. |
| 4 | **Crear cuenta** | Nombre (cómo quiere que lo llamen), correo y contraseña. La contraseña muestra una lista de requisitos y un medidor de fortaleza. |
| 5 | **Aviso de bienestar** | «AuroraCare es una herramienta de bienestar, no un dispositivo médico.» Debe aceptarse para continuar. Si no se puede guardar la aceptación, se avisa y se puede reintentar. |
| 6 | **Selección de modo** | Ver F3. |
| 7 | **Inicio** | Pantalla principal (ver F4). |

> **Reglas**
> - **Contraseña:** largo mínimo y máximo definidos por la política de Firebase, con mayúscula, minúscula y número. El carácter especial es opcional y mejora el medidor. La app valida antes de enviar a Firebase.
> - **Reapertura:** si el usuario cierra la app a medias, la navegación lo devuelve al paso pendiente (aviso de bienestar o selección de modo). Nadie llega al inicio sin haberlos completado.
> - **Nombre:** no es el nombre legal. Es cómo la app lo saluda.
> - **Errores:** correo ya registrado, sin conexión, demasiados intentos y cuenta deshabilitada tienen mensaje propio y en lenguaje simple.

---

# F2 — INICIO DE SESIÓN

| # | Pantalla | Comportamiento |
| --- | --- | --- |
| 1 | **Inicio de sesión** | Correo y contraseña. Enlace a crear cuenta y a «¿Olvidó su contraseña?». |
| 2 | **Recuperar contraseña** | Se envía un correo de restablecimiento. Misma pantalla para adulto mayor y cuidador. |
| 3 | **Destino** | Según rol y estado: cuidador va al panel (F9); adulto mayor retoma aviso de bienestar, selección de modo o inicio. |

---

# F3 — MODO DE USO

El usuario no ve números de modo. Ve dos opciones:

| Modo | Texto en la app | Qué permite |
| --- | --- | --- |
| **Personal** (interno 2) | «Jugar y ver mi progreso» | Jugar, ver su progreso y su reporte. |
| **Con cuidador** (interno 3) | «Jugar, ver mi progreso y conectar con un cuidador» | Lo mismo, y además preparar una invitación para su cuidador (F8). |

- **Cambiar de modo:** Mi perfil › Mi modo de uso.
- **Volver al modo personal:** la app pregunta «¿Volver al modo personal?» y avisa que conserva todas sus partidas y su progreso, cancela cualquier invitación pendiente y retira el vínculo con el cuidador, si lo hay (ver F11).
- **Vincular cuidador** solo está disponible en el modo con cuidador. Si se intenta entrar por otra vía, la app regresa al inicio.
- Si no se puede confirmar el cambio o la desvinculación, el modo actual se mantiene y se puede reintentar.

---

# F4 — SESIÓN DE JUEGO

| # | Pantalla | Comportamiento |
| --- | --- | --- |
| 1 | **Inicio** | Saludo «Hola, [nombre]». Tarjeta del **desafío del día**. «Elija su práctica» con tres áreas: Recuerde y asocie (Memoria), Observe y responda (Atención) y Practique con sus manos (Motricidad). También «Respiración» y «Ver mi progreso». |
| 2 | **Elegir juego** | Cada área muestra sus juegos (catálogo abajo). Motricidad se divide en «Ejercitar mis movimientos» y «Practicar con mi teléfono». |
| 3 | **Consentimiento de métricas** | La primera vez, antes de la primera práctica, se pide autorización para guardar los resultados. Sin autorización se puede jugar, pero no se guardan resultados. Se puede retirar después (F10). |
| 4 | **Nivel** | Fácil, Intermedio o Avanzado, a elección de la persona. |
| 5 | **Demostración y práctica** | Los juegos con demostración la muestran antes de empezar. El usuario juega a su ritmo. |
| 6 | **Resultado** | Mensaje de ánimo, sin puntaje numérico ni lenguaje clínico. El resultado se guarda localmente y se envía al análisis; si el servidor tarda o falla, el score queda pendiente y se reintenta. |

**Catálogo de juegos (15)**

| Área | Juegos |
| --- | --- |
| **Memoria (4)** | Memorice clásico · Memorice de secuencias · ¿Qué cambió? · Recuerde el número |
| **Atención (3)** | Secuencias de colores · Toca el correcto · Contador de objetos |
| **Motricidad (8)** | Trazado guiado · Conecta los puntos · Colorear dentro del contorno · Tocar botones e imágenes · Deslizar entre imágenes · Arrastrar a su lugar · Buscar en una lista · Ampliar una imagen |

**Mis recuerdos.** Actividad de Memoria fuera del catálogo con puntaje: la persona crea categorías con sus propias preguntas y respuestas y luego juega a recordarlas. Lo que escribe se guarda solo en el teléfono y no se envía al servidor.

**Desafío del día.** Una meta diaria de práctica con barra de progreso, mensaje al completarla y un calendario de racha. Los avisos de constancia se describen en F9.

> **Reglas**
> - Las partidas se miden por área, no por juego. Los resultados se comparan solo con el propio historial, con el mismo nivel y dominio, no con otras personas.
> - Una sola partida no genera ninguna señal; ver SCORING.md.
> - Ningún resultado se presenta como un diagnóstico.

---

# F5 — RESPIRACIÓN GUIADA

| # | Pantalla | Comportamiento |
| --- | --- | --- |
| 1 | **Duración** | «¿Cuánto tiempo quiere respirar?» El usuario elige la duración. |
| 2 | **Sesión** | Guía animada: inhale suavemente, sostenga un instante, exhale despacio. Muestra el tiempo restante. |
| 3 | **Cierre** | Mensaje de cierre. «Continúe cuando lo desee.» |

No genera métricas ni usa Firestore.

---

# F6 — PROGRESO Y REPORTE PERSONAL

| # | Pantalla | Comportamiento |
| --- | --- | --- |
| 1 | **Mi progreso** | Seguimiento de memoria, atención y motricidad de los últimos 28 días: última partida, nivel y detalle por área. Si no hay prácticas, lo dice. |
| 2 | **Reporte de mi progreso** | «Su práctica, en un vistazo»: resumen general, actividad por área y resultados por área. El texto del resumen lo redacta el servidor con OpenAI a partir de datos agregados, con un límite de 8 segundos; si no responde, se usa una plantilla local. |
| 3 | **PDF** | Se puede guardar como PDF y compartir. Al compartir, la persona elige la aplicación y el destinatario. |

Disponible en ambos modos.

---

# F7 — REGISTRO DEL CUIDADOR

| # | Pantalla | Comportamiento |
| --- | --- | --- |
| 1 | **Selección de rol** | «Soy cuidador o familiar.» |
| 2 | **Crear cuenta de cuidador** | Nombre, correo y contraseña, con la misma política de contraseñas. Enlace a iniciar sesión. |
| 3 | **Inicio de sesión de cuidador** | Correo, contraseña y recuperación de contraseña. |
| 4 | **Panel** | Entra al panel del cuidador (F9). Sin vínculo, muestra «Aún no tienes a nadie vinculado» y el botón «Escanear código QR». |

---

# F8 — VÍNCULO POR CÓDIGO QR

Solo el adulto mayor inicia el vínculo.

| # | Quién | Pantalla | Comportamiento |
| --- | --- | --- | --- |
| 1 | Adulto mayor | **Vincular Cuidador** | Mi perfil › Vincular Cuidador (solo en el modo con cuidador). |
| 2 | Adulto mayor | **Antes de generar el código** | Aviso: quien lo escanee podrá ver cuándo practicó, sus resultados y su reporte de progreso. El código sirve una sola vez y vence en 10 minutos. Se puede desvincular cuando quiera. Generar otro código reemplaza la invitación o el vínculo anterior. Botones: «Aceptar y generar» o «Cancelar». |
| 3 | Adulto mayor | **Código QR** | Se muestra el QR con el tiempo restante y avisos cuando está por vencer. Opciones: «Cancelar invitación» o «Generar uno nuevo» si venció. |
| 4 | Cuidador | **Escanear código** | Escanea con la cámara. Si el código venció, se canceló o ya se usó, la app lo dice y se puede volver a escanear. |
| 5 | Ambos | **Vínculo listo** | El adulto mayor ve su cuidador vinculado; el cuidador ve el panel. Ambos reciben un aviso de «vinculación lista». |

> **Reglas de seguridad**
> - El vencimiento lo fija el servidor, no el cliente.
> - El código es de un solo uso.
> - El QR no contiene nombre, correo ni identificadores cognitivos; las rutas de navegación tampoco.
> - Cada adulto mayor tiene como máximo un vínculo activo.

---

# F9 — PANEL DEL CUIDADOR

El cuidador ve señales interpretadas y actividad, no datos crudos ni lo que la persona escribió en Mis recuerdos.

| Sección | Qué muestra |
| --- | --- |
| **Actividad reciente** | La última práctica de cada área y cuándo practicó («Practicó ayer», «hace 3 días»). |
| **Historial** | Últimos 28 días, con días con práctica. |
| **Calendario** | Días con actividad y días con resultados más bajos, por mes. |
| **Resumen semanal** | Días con práctica de la semana, prácticas registradas y área más practicada. Se navega por semana. |
| **Reporte de progreso** | El mismo reporte compartido por la persona, con detalle por área y sugerencias de acompañamiento. |
| **Avisos** | Ver abajo. |
| **Configuración** | Familiar vinculado, notificaciones, recordatorios diarios, tema de colores, ayuda y soporte, cerrar sesión. Perfil con foto o avatar. |

**Avisos al cuidador.** Se generan en el teléfono, sin servidor de notificaciones:
- **Nuevo progreso:** el familiar registró una práctica.
- **Nueva área:** primera práctica en un área desde el vínculo.
- **Atención:** un área queda en «revisar» en **dos evaluaciones seguidas de días distintos**. Una sola evaluación no avisa.
- **Racha:** cinco días seguidos con práctica.
- **Vinculación lista** y **vínculo finalizado**.
- A las 19:00, con la app cerrada: recordatorio diario (opcional), «Hace unos días que no practica» (tres días sin prácticas nuevas) y resumen semanal del domingo.

El permiso de notificaciones se pide la primera vez que el cuidador entra al panel.

**Avisos al adulto mayor** (configurables en Mi perfil › Notificaciones): sugerencia de área a las 16:00 si hoy no practicó, felicitación por constancia a las 20:00 (3, 5, 7, 14, 21 y 28 días seguidos) y resumen de la semana el domingo a las 18:00. Sin puntajes.

---

# F10 — DATOS Y PRIVACIDAD (DERECHOS ARCO)

Acceso: Mi perfil › Mis datos y privacidad («Usted decide sobre sus datos»). Responsable de privacidad: Daniela Castillo Gallegos.

| Derecho | Cómo se ejerce en la app |
| --- | --- |
| **Acceso** | Ver «Datos de mi cuenta» y «Descargar mis datos»: una copia en JSON con los datos de cuenta y los resultados disponibles. |
| **Rectificación** | «Corregir mi nombre» desde la misma pantalla. Para otros datos se usa la solicitud al equipo de privacidad. |
| **Cancelación** | Dos niveles. **Borrar mi historial y conservar mi cuenta:** elimina las sesiones del perfil. **Eliminar mi cuenta y mis datos:** elimina cuenta, vínculos y datos del perfil; pide confirmar la contraseña; es irreversible y requiere conexión. Si falla a medias, queda una eliminación pendiente que se puede reanudar. |
| **Oposición** | «Retirar mi consentimiento»: se deja de guardar resultados, se retira el acceso del cuidador al resumen y, para volver a registrar prácticas, hay que autorizar de nuevo. Es reversible. |
| **Otras solicitudes** | «Contactar al equipo de privacidad»: la app prepara un correo con la solicitud (acceso, rectificación u otra) para que la persona lo envíe; no incluye contraseñas ni códigos QR. |

Además: política de privacidad y «Ayuda y soporte» con preguntas frecuentes sobre qué datos se guardan, qué ve un cuidador, cómo dejar de compartir, qué recibe OpenAI y qué ocurre al compartir un PDF.

> **Plazo y confirmación.** La eliminación de cuenta se confirma reingresando la contraseña dentro de la app; no hay correo de confirmación. El plazo de respuesta que se declara a las personas para atender solicitudes ARCO es de 30 días corridos. La Ley 21.719 fue postergada por la Ley 21.855 (publicada el 23-11-2026) y entra en vigencia el 15-10-2027; hasta entonces el proyecto aplica sus principios como buena práctica, no como obligación vigente.

---

# F11 — DESVINCULACIÓN

| # | Quién | Pantalla | Comportamiento |
| --- | --- | --- | --- |
| 1 | Adulto mayor | **Desvincular cuidador** | Desde la pantalla de vínculo, o al volver al modo personal (F3). |
| 2 | Adulto mayor | **Confirmación** | Aviso de que el cuidador dejará de ver su actividad. |
| 3 | Efecto | **Revocación** | El cuidador pierde el acceso. Los datos de la persona permanecen en su cuenta. |
| 4 | Cuidador | **Aviso** | Recibe «Vínculo finalizado» y vuelve al estado sin vínculo. |

El cuidador también puede terminar el vínculo desde su configuración («¿Dejar de ser cuidador?»). Se avisa al familiar y, si más adelante quiere volver, puede mostrarle un código nuevo. Si no se puede confirmar la desvinculación por falta de conexión, el vínculo no se da por terminado.

---

# RESPONSABLES

| Responsable | Flujos |
| --- | --- |
| **Benjamín Valle** | F1, F2, F3, F4 (Memoria), F5 y F6 |
| **Eduardo Villanueva** | F4 (Atención), F7, F8 (cuidador) y F9 |
| **Daniela Castillo** | F4 (Motricidad, base común y analizador), F8 (arquitectura y seguridad), F10 y F11 |

---

# HISTORIAL DE VERSIONES

| Versión | Fecha | Cambios |
| --- | --- | --- |
| v1.0 | Agosto 2026 | Versión inicial. |
| v1.1 | Octubre 2026 | Se elimina el Modo 1; F4 rehecho con 9 juegos; Motricidad en lugar de Praxias; regla de push tras dos ROJO. |
| v2.0 | Diciembre 2026 | Alineado con la aplicación publicada: 15 juegos, selección de rol, desafío del día, reporte PDF, avisos, vínculo QR real, ARCO desde Mis datos y privacidad, desvinculación por ambas partes. Se retira la verificación de correo. |

*AuroraCare · USER_FLOWS.md v2.0 · Diciembre 2026 · Daniela Castillo, Benjamín Valle, Eduardo Villanueva — Duoc UC*
