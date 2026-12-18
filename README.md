# Entornos de desarrollo con Docker

Uso este conjunto de scripts para generar la configuración de Docker Compose de un proyecto y controlar sus servicios desde Make.

## Probar WordPress con MySQL

Necesitas Git, Bash, Make y Docker con Compose v2. Elige un directorio de destino nuevo, sin espacios en el nombre. El generador escribe la configuración en ese directorio y puede sobrescribir archivos existentes.

```bash
git clone https://github.com/Oscar-Abad-Folgueira/docker-infra-scripts.git
cd docker-infra-scripts
make create STACK=wordpress TARGET=../demo WEB_PORT=8088 DB_PORT=33088 ADMINER_PORT=8089
```

Revisa el archivo `../demo/docker-compose.yml` antes de iniciar los servicios. Las plantillas son para desarrollo local y usan valores de ejemplo. Limita los puertos a tu equipo si trabajas en una red compartida.

```bash
make up TARGET=../demo
make ps TARGET=../demo
```

Abre [WordPress](http://localhost:8088) cuando MySQL haya terminado de arrancar. Si tarda, puedes consultar el registro con `make logs TARGET=../demo SERVICE=db`. Sal con Ctrl+C.

Para detener el entorno conservando los volúmenes de datos, ejecuta `make down TARGET=../demo`.

## Otras plantillas

- `wordpress`, `drupal`, `october`, `magento`, `prestashop`
- `laravel`, `node`, `nextjs`, `strapi`, `nestjs`
- `python-fastapi`, `django`
- `react-vite`, `vue-vite`, `sveltekit`
- `postgres`, `mysql`, `mariadb`, `redis`, `mongodb`
- `phpmyadmin`, `adminer`, `nginx`, `apache-php`

Cambia el valor de `STACK` y utiliza una carpeta distinta para cada entorno. Consulta la [tabla de comandos](SCRIPTS_TABLE.md) para ver cómo preparar proyectos, consultar registros y hacer copias de seguridad.
