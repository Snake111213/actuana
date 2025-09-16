# 🚀 Guía para Subir el Proyecto a GitHub

Esta guía te ayudará a subir tu proyecto Actuana Education a un repositorio de GitHub paso a paso.

## 📋 Prerrequisitos

1. **Git instalado** en tu computadora
2. **Cuenta de GitHub** creada
3. **Terminal/CMD** abierto en la carpeta del proyecto

## 🛠️ Pasos para Subir al Repositorio

### 1. Verificar Git
Primero verifica que Git esté instalado:
```bash
git --version
```

Si no tienes Git instalado, descárgalo desde: https://git-scm.com/

### 2. Inicializar el Repositorio Local
En la carpeta `Actuana verde`, ejecuta:
```bash
git init
```

### 3. Configurar Git (si es la primera vez)
```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-email@ejemplo.com"
```

### 4. Añadir Archivos al Repositorio
```bash
git add .
```

### 5. Hacer el Primer Commit
```bash
git commit -m "Initial commit: Actuana Education Platform"
```

### 6. Crear Repositorio en GitHub

1. Ve a [GitHub.com](https://github.com)
2. Haz clic en el botón **"New"** o **"+"** → **"New repository"**
3. Nombra tu repositorio: `actuana-education` o `actuana-verde`
4. Añade una descripción: `Plataforma educativa para robótica y programación`
5. Selecciona **Public** (o Private si prefieres)
6. **NO marques** "Add a README file" (ya tenemos uno)
7. Haz clic en **"Create repository"**

### 7. Conectar con el Repositorio Remoto
Copia la URL de tu repositorio y ejecuta:
```bash
git remote add origin https://github.com/tu-usuario/nombre-del-repositorio.git
```

Ejemplo:
```bash
git remote add origin https://github.com/mi-usuario/actuana-education.git
```

### 8. Subir los Archivos
```bash
git branch -M main
git push -u origin main
```

## ✅ ¡Listo! Tu Proyecto Está en GitHub

Ahora puedes:
- Ver tu proyecto en: `https://github.com/tu-usuario/nombre-del-repositorio`
- Compartir el enlace con otros
- Clonar el proyecto en otras computadoras
- Colaborar con otros desarrolladores

## 🌐 Activar GitHub Pages (Opcional)

Para que tu sitio web esté disponible online:

1. Ve a tu repositorio en GitHub
2. Haz clic en **"Settings"** (Configuración)
3. Busca la sección **"Pages"** en el menú lateral
4. En **"Source"** selecciona **"Deploy from a branch"**
5. Selecciona **"main"** como branch y **"/ (root)"** como folder
6. Haz clic en **"Save"**

Tu sitio estará disponible en:
`https://tu-usuario.github.io/nombre-del-repositorio/`

## 🔄 Comandos Útiles para el Futuro

### Actualizar el Repositorio
Cuando hagas cambios al proyecto:
```bash
git add .
git commit -m "Descripción de los cambios"
git push
```

### Ver el Estado
```bash
git status
```

### Ver el Historial
```bash
git log --oneline
```

### Clonar en Otra Computadora
```bash
git clone https://github.com/tu-usuario/nombre-del-repositorio.git
```

## 🆘 Solución de Problemas Comunes

### Error: "remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/tu-usuario/nombre-del-repositorio.git
```

### Error: "failed to push some refs"
```bash
git pull origin main --allow-unrelated-histories
git push -u origin main
```

### Cambiar URL del Repositorio
```bash
git remote set-url origin https://github.com/tu-usuario/nuevo-nombre-repositorio.git
```

## 📝 Notas Importantes

- **Credenciales**: Las credenciales del curso (usuario: actuana, contraseña: actuana) están documentadas en el README
- **Archivos incluidos**: Todos los archivos HTML, CSS, JS y documentación
- **Estructura preservada**: La estructura de carpetas se mantiene intacta
- **Funcionalidad**: El sistema de login y todas las funcionalidades están operativas

## 📞 Ayuda Adicional

Si necesitas ayuda:
- [Documentación oficial de Git](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [GitHub Pages Documentation](https://pages.github.com/)

¡Tu proyecto Actuana Education ya está listo para el mundo! 🎉
