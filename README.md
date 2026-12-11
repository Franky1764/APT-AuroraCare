<div align="center">

# AuroraCare

**Estimulación cognitiva y seguimiento del bienestar para personas mayores, con acompañamiento opcional de un cuidador.**

![Plataforma](https://img.shields.io/badge/plataforma-Android-3DDC84?logo=android&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Backend](https://img.shields.io/badge/backend-FastAPI-009688?logo=fastapi&logoColor=white)
![Infraestructura](https://img.shields.io/badge/infraestructura-Cloud%20Run-4285F4?logo=googlecloud&logoColor=white)
![Versión](https://img.shields.io/badge/versión-1.0.0-1F3A5F)
![Estado](https://img.shields.io/badge/estado-prueba%20cerrada-E0A526)

Proyecto de título · Ingeniería en Informática · Duoc UC
Cliente: DIDECO, Municipalidad de Huechuraba

</div>

---

## Qué es AuroraCare

AuroraCare es una aplicación móvil para Android que ayuda a las personas mayores a mantener activa su mente y a ver su propio progreso de forma clara y amable. Combina juegos breves, reportes de bienestar y un modo opcional para que un cuidador acompañe a distancia.

> **Importante:** AuroraCare es una herramienta de apoyo y bienestar. **No es un dispositivo médico, no entrega diagnósticos y no reemplaza a un profesional de la salud.**

## Estado del proyecto

| Hito | Estado |
| --- | --- |
| Desarrollo (5 sprints) | Completado el 05-12-2026 |
| Aplicación publicada en Google Play | Sí |
| Prueba cerrada | En curso desde el 30-11-2026 |
| Solicitud de acceso a producción | Se envía al terminar la prueba cerrada |
| Cierre, defensa y transferencia | En curso (06-12 al 20-12-2026) |

## Qué ofrece

**Para la persona mayor**

- **15 juegos** repartidos en tres áreas: memoria (4), atención (3) y motricidad (8), incluidos ejercicios para aprender a usar el teléfono.
- **Respiración guiada** y actividades pensadas para sesiones cortas.
- **Progreso real**: la tendencia aparece solo cuando hay suficientes sesiones comparables, y nunca se rellena con valores inventados.
- **Reportes de bienestar** en lenguaje simple, con aviso médico incluido.
- **Recordatorios** locales en el teléfono, sin enviar datos a servidores externos.

**Para el cuidador**

- Vinculación con la persona mayor mediante **código QR**.
- Panel de seguimiento con los resultados y reportes de la persona acompañada.

## Privacidad por diseño

- Los datos de uso se tratan de forma **pseudoanónima**: el análisis de sesiones no recibe identidad ni identificadores del perfil.
- **Minimización de datos**: los reportes se generan solo con resúmenes agregados, sin texto libre ni historial individual.
- **Derechos ARCO** (acceso, rectificación, cancelación y oposición) ejercibles desde la propia app; la cancelación se confirma con la contraseña de la cuenta.
- Las puntuaciones se calculan con reglas **deterministas y explicables**, publicadas en [`SCORING.md`](Fase%202/Evidencias%20Proyecto/Evidencias%20de%20Sistema/aurora_care/SCORING.md). La IA solo redacta el texto del reporte y no participa en el cálculo.
- Si el servicio de IA falla o tarda, el reporte se entrega con una plantilla local con los mismos datos.

## Tecnologías

| Capa | Tecnología |
| --- | --- |
| Aplicación móvil | Flutter y Dart (Android), con módulos nativos en Kotlin para recordatorios |
| Autenticación y datos | Firebase Authentication y Cloud Firestore, con reglas de seguridad propias |
| Backend | Python y FastAPI: análisis de sesiones y generación de reportes |
| Infraestructura | Google Cloud Run, con verificación de la app mediante Firebase App Check |
| Reportes con IA | API de OpenAI (modelo `gpt-6-luna`), con respaldo local |
| Gestión del proyecto | Scrum con Jira, 5 sprints (31-08 al 05-12-2026) |

## Arquitectura en una mirada

```
┌──────────────────┐      sesiones y reportes      ┌──────────────────────┐
│  App Flutter     │ ────────────────────────────▶ │  Backend FastAPI     │
│  (Android)       │ ◀──────────────────────────── │  (Cloud Run)         │
└────────┬─────────┘     resultado y texto         └──────────┬───────────┘
         │                                                    │
         │ autenticación y datos                              │ solo agregados
         ▼                                                    ▼
┌──────────────────┐                                ┌──────────────────────┐
│ Firebase Auth +  │                                │ OpenAI (opcional,    │
│ Cloud Firestore  │                                │ con plantilla local) │
└──────────────────┘                                └──────────────────────┘
```

El detalle de capas, decisiones y flujos está en [`ARCHITECTURE.md`](Fase%202/Evidencias%20Proyecto/Evidencias%20de%20Sistema/aurora_care/ARCHITECTURE.md), [`LAYERS_GUIDE.md`](Fase%202/Evidencias%20Proyecto/Evidencias%20de%20Sistema/aurora_care/LAYERS_GUIDE.md) y [`USER_FLOWS.md`](Fase%202/Evidencias%20Proyecto/Evidencias%20de%20Sistema/aurora_care/USER_FLOWS.md).

## Cómo ejecutarlo

Requisitos: Flutter con Dart 3.13 o superior, Python 3.11 o superior y un proyecto Firebase propio.

```sh
# 1. Backend (desde la raíz de la aplicación)
pip install -r backend/requirements.txt
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000

# 2. Aplicación
flutter pub get
flutter run --dart-define=AURORACARE_API_BASE_URL=http://10.0.2.2:8000
```

`10.0.2.2` es la dirección con la que el emulador de Android llega al equipo de desarrollo. Para un entorno desplegado se usa siempre HTTPS. La clave de OpenAI (`OPENAI_API_KEY`) es opcional y va en el entorno o en `backend/.env`, nunca en Git.

Pruebas del backend (no llaman a OpenAI):

```sh
python -m unittest backend.test_scoring -v
```

La guía completa de configuración y despliegue está en el [README de la aplicación](Fase%202/Evidencias%20Proyecto/Evidencias%20de%20Sistema/aurora_care/README.md).

## Qué hay en este repositorio

| Carpeta | Contenido |
| --- | --- |
| [Fase 1](Fase%201) | Evidencias individuales y grupales de la primera fase. |
| [Fase 2](Fase%202) | Evidencias del proyecto: [documentación](Fase%202/Evidencias%20Proyecto/Evidencia%20de%20Documentaci%C3%B3n), [presentación](Fase%202/Evidencias%20Proyecto/Presentaci%C3%B3n%20Proyecto) y [código fuente](Fase%202/Evidencias%20Proyecto/Evidencias%20de%20Sistema/aurora_care). |
| [Fase 3](Fase%203) | Diarios de reflexión individuales y [presentación final](Fase%203/Evidencias%20Grupales). |

## Documentación y transferencia

| Documento | Para qué sirve |
| --- | --- |
| [Manual técnico y de operación](Fase%202/Evidencias%20Proyecto/Evidencia%20de%20Documentaci%C3%B3n/Transferencia_AC-TRF-01_Manual_Tecnico_y_Operacion.docx) | Instalar, operar y mantener el sistema. |
| [Manual de usuario](Fase%202/Evidencias%20Proyecto/Evidencia%20de%20Documentaci%C3%B3n/Transferencia_AC-TRF-02_Manual_de_Usuario.docx) | Uso de la app por personas mayores y cuidadores. |
| [Acta de transferencia e inventario](Fase%202/Evidencias%20Proyecto/Evidencia%20de%20Documentaci%C3%B3n/Transferencia_AC-TRF-03_Acta_Transferencia_e_Inventario.docx) | Qué se entrega y en qué estado. |
| [Guía de privacidad y derechos ARCO](Fase%202/Evidencias%20Proyecto/Evidencia%20de%20Documentaci%C3%B3n/Transferencia_AC-TRF-04_Guia_Privacidad_y_Derechos_ARCO.docx) | Tratamiento de datos y ejercicio de derechos. |
| [Índice general](Fase%202/Evidencias%20Proyecto/Evidencia%20de%20Documentaci%C3%B3n/00_Indice_General.docx) | Mapa de todos los documentos del proyecto. |

## Equipo

| Persona | Rol |
| --- | --- |
| **Daniela Castillo** | Líder técnica |
| **Benjamín Valle** | Equipo de desarrollo |
| **Eduardo Villanueva** | Equipo de desarrollo |

Con la guía de la Escuela de Informática y Telecomunicaciones de Duoc UC y el apoyo de DIDECO Huechuraba.

---

<div align="center">
<sub>AuroraCare · Herramienta de apoyo y bienestar, no es un dispositivo médico.</sub>
</div>
