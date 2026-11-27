# 🔭 Plan de Estudios Interactivo — Licenciatura en Astronomía (FCAGLP - UNLP)

[![Licencia: GPL v3](https://img.shields.io/badge/Licencia-GPLv3-blue.svg)](./LICENSE)

Herramienta web interactiva para organizar la cursada, llevar el registro de notas y materias optativas, controlar correlativas y exportar tu plan de estudios de la **Licenciatura en Astronomía** (Facultad de Ciencias Astronómicas y Geofísicas — UNLP).

👉 **[Abrir la aplicación](https://petercantropvs.github.io/Plan-de-Estudios/)**

> **Nota:** Esta es una herramienta independiente y no oficial. No reemplaza al sistema SIU Guaraní ni tiene validez administrativa.

---

## 🪐 Funcionalidades

- **Control automático de correlativas:** habilita materias para cursar (correlativas cursadas) o rendir final (correlativas aprobadas) y alerta si se carga una nota con correlativas pendientes.
- **Seguimiento de estados y alertas:** marcá materias *en curso*, *cursada aprobada*, *preparando final* o *aprobadas*, con aviso visual cuando una cursada está a menos de 12 meses de vencer.
- **Gestión de optativas y cierre de carrera:** cargá optativas cuatrimestrales (0.5 pts) y anuales (1 pt) hasta completar los 5 puntos requeridos, y configurá el nombre y correlativas de tu Seminario y Tesis.
- **Estadísticas:** calcula promedio con y sin aplazos (hasta 3 intentos por materia) y porcentaje de avance replicando el esquema de 26 ítems del SIU.
- **Enlaces por materia:** guardá hasta 4 accesos directos por materia (Classroom, Drive, programas, apuntes).
- **Exportación:**
  - **PDF:** diseño optimizado de una sola página A4 listo para compartir o imprimir.
  - **CSV:** tabla compatible con Excel y Google Sheets.
  - **JSON:** respaldo completo para guardar tu progreso o pasarlo a otro dispositivo.
- **Modo claro y modo oscuro.**

---

## 💾 Privacidad y guardado de datos

La aplicación funciona **100% en tu navegador**, sin servidores ni cuentas de usuario. Tu progreso se guarda automáticamente en el almacenamiento local (`localStorage`) de tu dispositivo.

> **Recomendación:** si vas a limpiar las cookies/caché del navegador o cambiar de computadora, usá la opción **Guardar JSON** en el menú superior para tener una copia de seguridad, y usala para llevarte la app con tu plan a tus otros dispositivos.

---

## 🧪 ¿Encontraste un error o tenés una sugerencia?

Esta es la primera versión en prueba. Si notás algún error en las correlativas, un problema visual al exportar o tenés ideas para mejorar la herramienta, podés abrir un [Issue](https://github.com/Petercantropvs/Plan-de-Estudios/issues) en este repositorio o escribirme directamente.

---

## 🗺️ Próximos pasos

En desarrollo en paralelo:
- Soporte para las demás carreras de la FCAGLP (**Geofísica** y **Meteorología y Ciencias de la Atmósfera**).
- Opción de **plan en blanco** personalizable para cualquier carrera o facultad.

---

## 🛠️ Tecnologías y uso local

Construida como aplicación de archivo único (`plan.html`) usando **React 18**, **Tailwind CSS** y **Babel** vía CDN, sin pasos de compilación. Para correrla localmente alcanza con descargar el repositorio y abrir `plan.html` en cualquier navegador.

---

## 📄 Licencia

Este proyecto es software libre distribuido bajo la **Licencia Pública General de GNU v3.0 (GPLv3)** o posterior. Consultá el archivo [LICENSE](./LICENSE) para más detalles.

Desarrollado por **Pedro G. Villegas**.