# 📖 Mi Guía de GitHub - Jaider Medina

Este repositorio es una bitácora personal para recordar los comandos y procesos de Git aprendidos durante mis proyectos en la Universidad ECCI.

---

## 🚀 1. Crear un Repositorio Nuevo
1. Crear carpeta en el escritorio.
2. Abrir en VS Code y ejecutar en terminal:
   - `git init`
   - `git branch -M main`
3. Crear el repo en GitHub.com (sin archivos iniciales).
4. Vincular local con remoto:
   - `git remote add origin URL_DEL_REPO`

## 🛠️ 2. Ciclo de Actualización (La "Vieja Confiable")
Cada vez que haga cambios en mis códigos del PIC, diseños de SolidWorks o este README:
1. `git add .` (Prepara los archivos).
2. `git commit -m "Descripción de lo que hice"` (Crea el paquete).
3. `git push` (Sube a la nube).

## 📂 3. Estructura de Carpetas Sugerida
Para mis proyectos de robótica, usar carpetas descriptivas:
- `/Codigo_PIC`: Archivos .c y .hex.
- `/Simulacion`: Archivos de CoppeliaSim o Proteus.
- `/CAD`: Diseños de SolidWorks del brazo o chasis.

---
*Nota: No olvidar usar el Token de Acceso Personal (PAT) si GitHub pide contraseña al hacer push.*