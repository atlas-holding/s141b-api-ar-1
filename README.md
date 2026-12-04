# s141b-api



## Stack
- Langage : ${{ values.language }}
- CI/CD : Tekton → Harbor → ArgoCD
- Plateforme : DxP

## Démarrage rapide
```bash
# Cloner le repo
git clone <repo-url>
cd s141b-api

# Lancer en local
docker build -t s141b-api .
docker run -p 8080:8080 s141b-api
```
