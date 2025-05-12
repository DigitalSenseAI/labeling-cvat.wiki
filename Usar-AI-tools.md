Ahora, con el comando 5.b. de la instalación solo buildeamos con las capacidades de tener las AI tools en el Docker pero aún no tenemos nada, estos son los pasos a seguir para eso hay que tener Nuclio. Si lo estás instalando en un servidor donde ya hay un cvat existente, ya va a tener esto, sino, entonces:

Instalar Nuclio:

1. `wget [https://github.com/nuclio/nuclio/releases/download/](https://github.com/nuclio/nuclio/releases/download/)1.13.0/nuctl-1.13.0-linux-amd64)`
2. Pedirle al tío o a Mati que tire un sudo:
    1. `pwd`
    2. pasarle el path al tío o a Mati
    3. que corran desde él los comandos:
    `sudo chmod +x nuctl-1.13.0-linux-amd64`
        
        `sudo ln -sf $(pwd)/nuctl-1.13.0-linux-amd64 /usr/local/bin/nuctl`
        

Una vez que está nuclio instalado ya se pueden activar las funciones de auto etiquetado que vienen por defecto de CVAT como yolov3, con el comando:

`./serverless/deploy_cpu.sh serverless/openvino/omz/public/yolo-v3-tf`

Lo mismo va a ser para cualquier tool que tengas, cambiando el path a donde está la carpeta /nuclio de esa tool. Por ejemplo, si el repo que te forkeaste es el de DSense que ya tiene Uflow implementado, entonces corriendo el comando:

`./serverless/deploy_cpu.sh serverless/pytorch/anomalib/uflow/`

Se activa la herramienta de Uflow en cvat para autolabeling.

→ Importante:

Cada una de estas funciones se crea en un puerto, ese es el puerto del servidor con el cual se va a comunicar la aplicación para hacer la inferencia, por lo que el puerto también debe estar habilitado por el tío:

1. Uso comando para mirar las funciones de nuclio que están corriendo y en qué puerto:
    
    `nuctl get functions`
    
2. Le pido al tío que abra ese puerto