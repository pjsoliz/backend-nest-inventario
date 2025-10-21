## git
- iniciar nuevo repositorios
```
git init
```
```
git add .
```
```
git commit -m "proyecto base nest"
```
- subir a github
- Requisitos = crar cuenta github
- Requisito = crear nuevo repositorio github
- Asociar git local con el remoto.
```
git remote add origin url_repositorio_remoto
```
- subir cambios al repositori remoto github
```
git push origin master
git push origin develop
```
- listar ramas
```
git branch
```

## git flow
```
git flow init
```
- agregar un nuevo feature
```
git flow feature start add-congiguration
```
- finalizar feautre
```
git flow feature finish add-congiguration
