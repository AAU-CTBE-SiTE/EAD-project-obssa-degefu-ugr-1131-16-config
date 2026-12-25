# Ferfer Tera Restaurant — Spring Cloud Config repository

This repository holds the YAML files served by Config Server for
`EAD-project-obssa-degefu-ugr-1131-16`.

Config Server reads this Git repository. Each client loads:

- `application.yml` for shared defaults
- `{spring.application.name}.yml` for that service
- `{spring.application.name}-{profile}.yml` when `dev` or `docker` is active

## Profiles

- `dev`: local processes on this machine, PostgreSQL on localhost
- `docker`: Compose DNS names such as `eureka-server` and `postgres`

Select a profile with `SPRING_PROFILES_ACTIVE`.

## Secrets

JWT secrets and database passwords are not stored here. Use environment
variables such as `JWT_SECRET` and `DB_PASSWORD`.
