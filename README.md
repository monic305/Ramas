# NestJS Multi-Environment Project

Proyecto NestJS configurado para múltiples entornos de desarrollo.

## 🌿 Ramas Disponibles

### `master` - Producción
- **Entorno**: Producción
- **Puerto API**: 3002
- **Base de datos**: PostgreSQL en puerto 5434
- **Archivo de configuración**: `.production.env`
- **URL**: http://localhost:3002/docs

### `develop` - Desarrollo
- **Entorno**: Desarrollo local
- **Puerto API**: 3000
- **Base de datos**: PostgreSQL en puerto 5432
- **Archivo de configuración**: `.develop.env`
- **URL**: http://localhost:3000/docs

### `staging` - Staging
- **Entorno**: Staging/Pre-producción
- **Puerto API**: 3001
- **Base de datos**: PostgreSQL en puerto 5433
- **Archivo de configuración**: `.staging.env`
- **URL**: http://localhost:3001/docs

## 🚀 Flujo de Trabajo

### Para trabajar en desarrollo:
```bash
git checkout develop
cp .develop.env .env
npm run start:dev
```

### Para probar en staging:
```bash
git checkout staging
docker-compose -f docker-compose.stg.yml up -d
```

### Para desplegar en producción:
```bash
git checkout master
docker-compose -f docker-compose.prod.yml up -d
```

## 📊 Resumen de Puertos

| Entorno | API | PostgreSQL | pgAdmin |
|---------|-----|------------|---------|
| Desarrollo | 3000 | 5432 | 5050 |
| Staging | 3001 | 5433 | 5051 |
| Producción | 3002 | 5434 | 5052 |

## 🔗 Repositorio
**URL**: https://github.com/monic305/Ramas.git
