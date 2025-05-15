([https://docs.cvat.ai/docs/administration/basics/installation/](https://docs.cvat.ai/docs/administration/basics/installation/))

Pre-requisites:  

- Docker
- Google Chrome
1. `git clone --recurse-submodules git@github.com:DigitalSenseAI/labeling-cvat.git`
2. `cd labeling-cvat`
3. Creo archivo **.env** **que va a definir la variable de entorno con la IP del servidor, este archivo se corre cada vez que se levanta el Docker de CVAT, segurando que esa variable de estado siempre esté bien definida:
    
    `nano .env`
    
    pego:    *CVAT_HOST=IP-ADDRESS*
    
4. En el archivo **docker-compose.yml** cambiar el puerto de 8080 al deseado:
    
    ```
    services:
      traefik:
        ...
        ...
        ports:
          - <YOUR_WEB_PORTAL_PORT>:8080
          - 8090:8090
    ```
    
    Es importante acá saber que por seguridad, el <YOUR_WEB_PORTAL_PORT> que elijas de manera random en un servidor, no va a estar abierto.
    
    4.a. Pedirle al tío que te habilite ese puerto que vos elegiste para que puedas entrar
    
5. Hasta acá es la instalación básica que se puede levantar levantando los contenedores, buildeando porque hicimos cambios en el docker-compose. Hay dos opciones:
    1. Para buildear CVAT pelado sin las AI tools:
        
        `docker compose up -d --build`
        
    2. Para para levantar cvat con accesso a las auto-labeling tools, hay que hacer el compose de esta manera:
        
        `docker compose -f docker-compose.yml -f components/serverless/docker-compose.serverless.yml up -d --build`
        
        Si ya se buildeó con el comando (a.), para luego rebuildear con las AI tools hay que correr antes un: `docker compose down` 
        
    
6. Una vez que se corre el comando para levantar el contenedor CVAT estará disponible en la dirección: 
    
    <*IP-ADDRESS*>*:*<YOUR_WEB_PORTAL_PORT>
    

1. Crear el usuario que será el manager de la aplicación:
    
    `docker exec -it cvat_server bash -ic 'python3 ~/manage.py createsuperuser'`
    
    Pedirá ponerle nombre y contraseña al usuario, con las que luego se ingresará a la plataforma en la dirección indicada en el paso (6.)