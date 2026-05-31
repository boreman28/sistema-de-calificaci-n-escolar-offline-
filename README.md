# Sistema de Calificación Escolar 2026

![Sistema de Calificación Escolar](assets/thumbnail.svg)

Aplicación web **offline** para la gestión de calificaciones, asistencia y boletines de estudiantes de nivel primario. Funciona completamente en el navegador sin necesidad de conexión a internet (excepto la carga inicial de librerías CDN).

> Creado por **Jorge Polanco** — [WhatsApp](https://wa.me/18097053529) · [GitHub](https://github.com/boreman28)

---

## ✨ Funcionalidades

### 📋 Datos del Aula
Configuración general: nombre del centro educativo, docente, grado, sección, turno, año lectivo. Gestión dinámica de **materias** (agregar/eliminar).

### 👨‍🎓 Estudiantes
Registro completo de estudiantes con: nombres, cédula, sexo, fecha de nacimiento, condición (Regular/Especial/Traslado), acudiente y teléfono. Tabla editable en línea.

### 📊 Calificaciones
- Organizadas por **trimestre** (I, II, III) y por **materia**
- Actividades evaluativas personalizables por materia (nombre y fecha)
- Escala de 0.0 a 5.0 (pasos de 0.1)
- **Promedio automático** por estudiante y materia
- Código de colores: 🟢 A (≥4.5), 🔵 B (≥3.5), 🟡 C (≥2.5), 🔴 D (<2.5)
- Tooltips con fecha de evaluación

### 📅 Asistencia
- Registro por trimestre y mes (3 meses por trimestre)
- Cuadrícula de 30 días por estudiante
- Ciclo de estados: vacío → **P** (Presente) → **A** (Ausente) → **T** (Tardanza)
- Conteo automático de P, A, T por mes
- Código de colores: 🟢 Presente, 🔴 Ausente, 🟡 Tardanza

### 🏆 Boletín y Cuadro de Honor
- **Boletín** individual por estudiante con promedios por materia y trimestre
- **Cuadro de Honor** con ranking automático, medallas 🥇🥈🥉, KPIs del grupo

### 🕐 Horario
Cuadrícula semanal (lunes a viernes) con 8 períodos configurables. Asignación de materias a cada bloque horario.

### 📥📤 Importar / Exportar Excel
- **Exportación** a `.xlsx` con múltiples hojas (estudiantes, calificaciones, asistencia, horario, consolidado)
- **Importación** del formato propio (restauración completa del sistema)
- **Importación genérica** desde otros formatos de Excel

---

## 🚀 Cómo usar

1. Abre el archivo `Sistema_Calificacion_Escolar.html` en cualquier navegador moderno (Chrome, Edge, Firefox, Safari).
2. Ingresa la contraseña por defecto: **`2026`**
3. Configura los datos del aula y los estudiantes.
4. Registra calificaciones y asistencia.
5. Exporta a Excel para respaldo o impresión.

> También puedes abrir `Sistema_de_Calificación_Escolar_2025c.xlsm` si prefieres trabajar directamente en Excel con macros VBA.

---

## 🛠️ Tecnologías

| Tecnología | Propósito |
|---|---|
| **HTML5 + CSS3** | Interfaz de usuario responsive |
| **JavaScript (Vanilla ES6+)** | Lógica completa del sistema |
| **SheetJS (xlsx)** ⓘ | Importación/exportación de Excel |
| **Font Awesome 6** | Iconografía |
| **VBA** | Macros del archivo Excel complementario |

Sin dependencias de frameworks, sin backend, sin base de datos. **100% del lado del cliente.**

---

## 📁 Estructura del proyecto

```
SistemaEscolar/
├── Sistema_Calificacion_Escolar.html   # Aplicación principal
├── Sistema_de_Calificación_2025c.xlsm  # Archivo Excel con macros VBA
├── css/
│   └── style.css                       # Estilos globales
└── assets/
    └── thumbnail.svg                   # Imagen de presentación
```

---

## 🔒 Seguridad

- Acceso protegido por contraseña (almacenada en `localStorage`)
- Opción de **bloquear** el sistema al retirarse del escritorio
- Posibilidad de cambiar la contraseña desde el mismo sistema

---

## 📆 Año lectivo 2026

- **Inicio:** 2 de marzo
- **Cierre:** 18 de diciembre
- **Trimestres:** Marzo-Mayo, Junio-Septiembre, Octubre-Diciembre
- **Recesos:** Julio (2 semanas) y Diciembre (vacaciones)

---

## 📄 Licencia

Uso educativo libre. Proyecto de código abierto.
