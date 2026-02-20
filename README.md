# 🏆 PROYECTO FINAL DAW: Plataforma de Gestión de Ligas Escolares

![Estado](https://img.shields.io/badge/Estado-MVP_Completado-success)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Django](https://img.shields.io/badge/Django-Full_Stack-092E20?logo=django)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-3.0-38B2AC?logo=tailwind-css)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql)

## 📖 Descripción del Proyecto

Este proyecto es una plataforma integral (Full-Stack) desarrollada para el **Proyecto Final del Ciclo Superior de Desarrollo de Aplicaciones Web (DAW)**. Su objetivo es automatizar y digitalizar por completo la gestión administrativa, la generación de calendarios y el seguimiento en tiempo real de los torneos deportivos escolares.

El sistema está diseñado bajo una arquitectura robusta que separa la lógica del backend (Python/Django) de las vistas (Tailwind CSS HTML), asegurando escalabilidad, máxima seguridad en la autenticación (PBKDF2/SHA256) y automatización profunda mediante transacciones en base de datos.

---

## ⚡ Características Principales (MVP Core)

*   🔐 **Sistema RBAC (Control de Acceso Basado en Roles):** Autenticación nativa segura con niveles de acceso granulares para Administradores, Profesores, Alumnos y Árbitros.
*   🛡️ **Gestión Integral de Clubes:** Panel CRUD para administrar equipos, vincular plantillas, asignar dorsales y adjuntar escudos (media static).
*   🧠 **"Motor Suizo" de Jornadas:** Generador algorítmico que calcula y empareja automáticamente los enfrentamientos en formato "Champions League", evitando cruces duplicados y conflictos de localía usando \`transaction.atomic()\`.
*   ⚽ **Actas Digitales Blindadas:** Interfaz exclusiva para el rol *Árbitro*. Una vez marcado un partido como "Finalizado", el sistema bloquea irreversiblemente modificaciones externas para mantener la integridad de los resultados.
*   📊 **Clasificación Dinámica y Responsiva:** Tabla automática renderizada por el servidor (SSR) que calcula instantáneamente puntos y *goal average*. Interfaz visual Mobile-First con coloreado adaptativo por cortes porcentuales (Champions, Play-offs, Eliminación).

---

## 🛠️ Stack Tecnológico

### Backend (Core Logic)
*   **Lenguaje:** Python 
*   **Framework Web:** Django (ORM, Enrutamiento, Middleware, Django Auth)
*   **Base de Datos:** MySQL Relacional (vía XAMPP)
*   **Panel Administrativo:** Django Admin Extendido con *Jazzmin*

### Frontend (User Interface)
*   **Renderizado:** Server-Side Rendering (SSR) mediante el Motor de Plantillas de Django.
*   **Estilos y Maquetación:** Tailwind CSS (Framework Utility-First).
*   **Arquitectura Visual:** Enfoque Mobile-First y estética *Glassmorphism*.

---

## 🚀 Instalación y Despliegue Local (Desarrollo)

Para probar este código fuente en tu propio entorno local Windows:

### Requisitos Previos
*   Python (3.10 o superior) instalado y agregado al PATH.
*   XAMPP instalado (Con los servicios Apache y MySQL en ejecución).

### Pasos de Instalación

1. **Clonar el repositorio:**
   \`\`\`bash
   git clone https://github.com/AbelHP7/PROYECTO-FINAL-DAW.git
   cd PROYECTO-FINAL-DAW/backend
   \`\`\`

2. **Activar el entorno virtual e Instalar dependencias:**
   \`\`\`bash
   python -m venv venv
   .\\venv\\Scripts\\activate
   pip install django django-jazzmin mysqlclient
   \`\`\`

3. **Configurar la Base de Datos:**
   Abre MySQL (desde XAMPP o phpMyAdmin) y crea una base de datos vacía llamada \`torneo_db\`.

4. **Aplicar las migraciones (Generar tablas SQL):**
   \`\`\`bash
   python manage.py makemigrations
   python manage.py migrate
   \`\`\`

5. **Arrancar el servidor de desarrollo:**
   \`\`\`bash
   python manage.py runserver
   \`\`\`
   Visita en tu navegador: \`http://localhost:8000/\`

---

**Autor:** Abel Hernández Porcel  
*Proyecto de Fin de Grado (DAW) - 2026*
