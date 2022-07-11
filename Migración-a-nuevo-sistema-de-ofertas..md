# Tareas previas

 * Cambiar la URL de `trabajo-nueva/` a la definitiva `trabajo/`
 * Cambiar el listado de ofertas de la home para que muestre las nuevas.
 * Deprecar la aplicación vieja de jobs.
 * ~~Hacer script de migración de usuarios (publishers)~~
    * ~~Crear los `UserCompanyProfile` con los datos viejos de `Company.owner`.~~
    * ~~Dropear el campo `owner` de la tabla `Company`~~
 * ~~Hacer script de migración de ofertas viejas a las nuevas según el documento de drive Migración ofertas de trabajo- Paso 1 y 2~~
 * ~~Hacer script de migración de JobsInactivated a el nuevo modelo de JobOfferComment según (título `Tabla de JobsInactivated` del drive)~~
 * Crear y configurar API keys de redes sociales. 
    * Para twitter, telegram, discourse, se obtiene directamente la API/Secret key de la página.
    * Para facebook las instrucciones están en el comando `joboffers/management/commands/create_facebook_page_token.py`
 * Agregar un job de cron para correr el comando `expire_old_offers`.
 * Agregar un job de cron para correr el comando `notify_pending_moderation_offers`.
 * ~~Hacer que asigne el usuario al crear una nueva compañía.~~
 * Limpiar la base de ofertas con company=NULL y después cambiar el campo para que no permita NULL