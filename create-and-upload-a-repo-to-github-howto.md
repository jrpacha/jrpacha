# Cómo crear un repositorio Git y subirlo a GitHub

## 1. Inicializar el repositorio local

En la carpeta de tu proyecto, ejecuta:

```zsh
git init -b main
git add .
git commit -m "Initial commit"
```

## 2. Crear el repositorio en GitHub y subirlo

### Opción A: Con GitHub CLI (`gh`)

```zsh
gh repo create nombre-del-repo --public --source=. --remote=origin --push
```

*(Usa `--private` en lugar de `--public` si quieres que sea privado).*

### Opción B: Manualmente desde github.com

1. Ve a [github.com/new](https://github.com/new) y crea un repositorio vacío (sin `README`, `.gitignore` ni licencia).
2. Conecta tu repositorio local y sube los cambios:

```zsh
git remote add origin https://github.com/TU_USUARIO/nombre-del-repo.git
git push -u origin main
```
