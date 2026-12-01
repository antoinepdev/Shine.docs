# Git Branching

## Get Started
```bash
git branch testing #create new branch
git checkout testing #switch to testing branch
git branch -m main #rename current branch
git branch -d main #delete branch
```

## Merge branches
Para fusionar los cambios de dos ramas en una se utiliza el comando `git merge`

1. Ir a la rama donde quieres que se aplíque el merge `git checkout rama-a`
2. Ejecuta `git merge rama-b`
3. Listo ahora los commits de la `rama-b` estarán disonibles también en la `rama-a`

> **Nota**: Si la `rama-a` y la `rama-b` modifican los mismos archivos a la vez habrá un conflicto de merge que deberá ser resuelto de forma manual.