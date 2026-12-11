# HealthBite AI

## 1. Integrantes

- Juan Ernesto Bautista Padilla
- Axel Navarrete
- Josué Tatayo
- Elian Arias

**Fecha:** 14/10/2026

---

## 2. Objetivo

HealthBite AI es una plataforma web inteligente que permite a los usuarios obtener información nutricional automática a partir de fotografías de alimentos. Mediante servicios de inteligencia artificial en la nube, el sistema identifica ingredientes, estima porciones y calcula calorías, macronutrientes y posibles alérgenos presentes en los platillos.

La plataforma también genera recomendaciones personalizadas de alimentación según objetivos específicos de salud como pérdida de peso, ganancia muscular, mantenimiento, control calórico o hábitos alimenticios saludables.

---

## 3. Alcance

### Incluye

- Registro e inicio de sesión de usuarios.
- Captura o carga de fotografías de alimentos.
- Análisis automático mediante servicios de IA en la nube.
- Cálculo estimado de calorías y macronutrientes.
- Identificación de posibles alérgenos.
- Historial de alimentos analizados.
- Perfil nutricional personalizado.
- Recomendaciones alimenticias basadas en objetivos.
- Panel de seguimiento diario.

### No incluye

- Diagnóstico médico.
- Sustitución de nutricionistas profesionales.
- Elaboración de tratamientos clínicos.
- Monitoreo de enfermedades mediante dispositivos médicos.
- Compra de alimentos o integración con supermercados.

---

## 4. Usuarios

### Usuario General

Personas interesadas en conocer el valor nutricional de sus comidas y mejorar sus hábitos alimenticios.

### Deportistas y Personas Fitness

Usuarios que requieren seguimiento detallado de proteínas, grasas y carbohidratos.

### Profesionales de Nutrición (Opcional)

Especialistas que podrían revisar información generada por la plataforma para sus pacientes.

---

## 5. Requisitos Fundamentales

| Código | Requisito | Prioridad |
|----------|-----------|-----------|
| RF-01 | Registro de usuarios mediante correo electrónico y contraseña | Esencial |
| RF-02 | Autenticación segura de usuarios | Esencial |
| RF-03 | Carga de fotografías desde el dispositivo | Esencial |
| RF-04 | Captura de fotografías mediante cámara | Importante |
| RF-05 | Identificación de alimentos mediante IA en la nube | Esencial |
| RF-06 | Estimación de porciones | Esencial |
| RF-07 | Cálculo de calorías | Esencial |
| RF-08 | Cálculo de proteínas, carbohidratos y grasas | Esencial |
| RF-09 | Identificación de alérgenos | Importante |
| RF-10 | Historial de análisis nutricionales | Esencial |
| RF-11 | Configuración de objetivos nutricionales | Esencial |
| RF-12 | Recomendaciones personalizadas | Esencial |

---

## 6. Requisitos No Funcionales

| Código | Requisito |
|----------|-----------|
| RNF-01 | Diseño responsive para dispositivos móviles y escritorio |
| RNF-02 | Tiempo de respuesta menor a 5 segundos por análisis |
| RNF-03 | Contraseñas almacenadas mediante hash seguro |
| RNF-04 | Comunicación cifrada mediante HTTPS |
| RNF-05 | Compatibilidad con Chrome, Edge, Firefox y Safari |
| RNF-06 | Disponibilidad mínima del 99% |

---

## 7. Casos de Uso

### CU-01 Analizar Alimento

**Actor:** Usuario

#### Precondiciones

- El usuario ha iniciado sesión.
- El usuario dispone de una fotografía o acceso a la cámara.

#### Flujo Principal

1. El usuario selecciona **Analizar Comida**.
2. El usuario carga o captura una fotografía.
3. El sistema envía la imagen al servicio de IA.
4. El sistema identifica los alimentos presentes.
5. El sistema estima la porción.
6. El sistema calcula calorías y macronutrientes.
7. El sistema identifica posibles alérgenos.
8. El sistema muestra los resultados.
9. El sistema guarda el análisis en el historial.

#### Flujos Alternativos

**A1. Imagen no válida**

- El sistema muestra un mensaje de error.
- Solicita cargar una nueva imagen.

**A2. No se detectan alimentos**

- El sistema informa que no fue posible identificar alimentos.
- Sugiere intentar nuevamente.

**A3. Servicio de IA no disponible**

- El sistema notifica la indisponibilidad temporal del servicio.

#### Postcondiciones

- El análisis queda almacenado en el historial del usuario.

---

### CU-02 Configurar Objetivos Nutricionales

**Actor:** Usuario

#### Precondiciones

- El usuario ha iniciado sesión.

#### Flujo Principal

1. El usuario accede a su perfil.
2. Selecciona la sección de objetivos nutricionales.
3. Define su objetivo.
4. Guarda la configuración.
5. El sistema actualiza las recomendaciones personalizadas.

#### Flujos Alternativos

**A1. Objetivo no seleccionado**

- El sistema solicita completar la información requerida.

#### Postcondiciones

- El objetivo nutricional queda registrado.

---

### CU-03 Consultar Historial

**Actor:** Usuario

#### Precondiciones

- El usuario ha iniciado sesión.
- Existen análisis almacenados.

#### Flujo Principal

1. El usuario accede a la sección Historial.
2. El sistema recupera los análisis guardados.
3. El usuario visualiza la información nutricional de consultas anteriores.

#### Flujos Alternativos

**A1. No existen registros**

- El sistema informa que aún no existen análisis registrados.

#### Postcondiciones

- El usuario consulta correctamente su historial nutricional.

---

## 8. Criterios de Aceptación

### CA-01 Registro de Usuario

**Dado** que un visitante se encuentra en la pantalla de registro,

**Cuando** ingresa un correo válido y una contraseña válida,

**Entonces** el sistema crea la cuenta y permite iniciar sesión.

---

### CA-02 Inicio de Sesión

**Dado** que un usuario está registrado,

**Cuando** introduce credenciales válidas,

**Entonces** accede a su panel principal.

---

### CA-03 Análisis de Alimento

**Dado** que el usuario ha iniciado sesión,

**Cuando** carga una fotografía válida de un alimento,

**Entonces** el sistema muestra los alimentos identificados, calorías y macronutrientes estimados.

---

### CA-04 Historial de Análisis

**Dado** que existen análisis previos registrados,

**Cuando** el usuario accede al historial,

**Entonces** el sistema muestra la lista de análisis realizados.

---

### CA-05 Objetivos Nutricionales

**Dado** que el usuario se encuentra en la sección de objetivos,

**Cuando** selecciona un objetivo y guarda los cambios,

**Entonces** el sistema actualiza las recomendaciones nutricionales.

---

## 9. Stack Tecnológico

### Frontend

- Svelte 5
- Tailwind CSS

### Backend

- Python
- FastAPI

### Base de Datos

- PostgreSQL

### Inteligencia Artificial

- OpenAI Vision API o Gemini Vision API.
- APIs de información nutricional para la estimación de calorías y macronutrientes.

> **Nota:** Se descarta el uso de YOLO y OpenCV local debido a restricciones de costos de infraestructura y al límite de 256 MB de RAM del servidor.

### Infraestructura

- Docker
- Nginx
- GitHub Actions
- Azure o AWS

---

## 10. Diseño de Interfaz

### Paleta de Colores

- Verde esmeralda (#14C38E)
- Turquesa (#10B8D6)
- Blanco (#FFFFFF)
- Gris claro (#F5F7F9)

### Navegación

- Dashboard
- Analizar Comida
- Historial
- Objetivos
- Perfil