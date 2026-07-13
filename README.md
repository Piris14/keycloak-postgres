# Ejercicio Keycloak + PostgreSQL

Este repositorio contiene la configuración para levantar un entorno de identidad mediante contenedores Docker.

## Instrucciones para ejecutar
1. Asegúrate de tener Docker instalado.
2. Levanta los contenedores con el comando:
   `docker compose up -d`
3. Accede a la consola de Keycloak en: `http://localhost:8080`
   - Usuario: `admin`
   - Contraseña: `admin`

## Componentes
- **Keycloak**: Servidor de identidad con importación automática de realm.
- **PostgreSQL**: Base de datos persistente para el almacenamiento de Keycloak.
