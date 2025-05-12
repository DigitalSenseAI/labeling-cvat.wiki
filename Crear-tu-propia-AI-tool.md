El ejemplo que se seguirá es el de Uflow, que en particular se configuró como un detector de masks con una única clase (anomalía). A lo largo de estas instrucciones se van a ver las distintas alternativas de inferencias que hay. 

1. Crear una carpeta para tu modelo en la carpeta **serverless** de cvat. Puede ir en cualquier lugar, pero si tu modelo es de pytorch, por ejemplo, se puede poner dentro de la carpeta de pytorch. En nuestro ejemplo de Uflow, se creó la estructura:
    - **cvat/**
        - …
        - **serverless/**
            - openvino/
            - …
            - **pytorch/**
                - foolwood/
                - …
                - **anomalib/**
                    - **uflow/**
                    - cfa/
        
        Vale la pena destacar que el path a esa carpeta desde el root de cvat es lo que se le pasa al comando (`./serverless/deploy_cpu.sh serverless/pytorch/anomalib/uflow/`) para activar la función de nuclio y poder usar la AI tool.
        
2. Dentro de esa carpeta siempre debe haber una carpeta que se llame **nuclio/**
3. Dentro de **nuclio/** esencialmente se necesitan 2 archivos, pero los volvemos 3, estos son:
    - main.py
    - model_handler.py (el opcional)
    - function.yml
    
    ### function.yml
    
    Este archivo esencialmente le indica a Nuclio qué correr y cómo correrlo. 
    
    En la primera sección de este archivo se selecciona el nombre, el tipo (uno de [detector](https://docs.cvat.ai/docs/manual/advanced/ai-tools/#detectors), [tracker](https://docs.cvat.ai/docs/manual/advanced/ai-tools/#trackers), [interactor](https://docs.cvat.ai/docs/manual/advanced/ai-tools/#interactors)) y el spec, que indica las clases y los tipos en el caso de los detectores.
    
    ```yaml
    metadata:
      name: uflow
      namespace: cvat
      annotations:
        name: UFlow
        type: detector
        spec: |
          [
            { "id": 0, "name": "anomaly", "type": "mask" },
          ]
    ```
    
    Por otro lado, la siguiente sección del archivo describe cómo será el contenedor y otra información como los triggers de la función.
    
    Le dice a Nuclio:
    
    - Handler
        
        Dónde está la función `handler` que va a correr cada vez que infiera.
        
    - Build
        
        Cómo construir el contenedor en donde correrá la función:
        
        - Qué imagen base usar.
        - Qué precisa tener instalado.
        - Qué dependencias necesita (librerías, archivos de pesos del modelo).
        - …
        
        En el caso de Uflow, precisa python al menos 3.11 entonces instalo ese, también curl, pip… Por otro lado, tengo subido en un drive el requirements.txt y lo descargo e instalo los requerimientos.
        
        Acá podría cambiar si se hiciera con conda por ejemplo, hay que instalar miniconda y crear el entorno… es la parte más específica de qué precisa tu función para correr.
        
    - Trigger - puerto!!
        
        Cómo se activa la función (por **HTTP**, cron, Kafka, etc.). 
        
        - Lo más importante de esta parte es el **puerto**, que  es el canal de entrada a tu función, y cualquier cliente (como CVAT, Postman o curl) necesita saber dónde conectarse.
        - El **puerto** va a tener que ser diferente para todas las funciones (si no se especifica se selecciona uno automáticamente).
        - Este puerto es el que anteriormente ya indicamos que debe abrir el tío cada vez que se crea una función nueva y se quiere usar.
    - Platform
        
        Siempre queda así en los ejemplos que he visto, pero por arriba parece que especifica algunos de los comportamientos de la función.
        
    
    ```yaml
    spec:
      description: UFlow from Anomalib
      runtime: 'python:3.11'
      handler: main:handler
      eventTimeout: 3000s
    
      build:
        image: cvat.pth.anomalib.uflow
        baseImage: ubuntu:22.04  # Base with proper GL libraries
    
        directives:
          preCopy:
            - kind: ENV
              value: DEBIAN_FRONTEND=noninteractive
    
            # 1. Install Python 3.11 and system dependencies
            - kind: RUN
              value: |
                apt-get update && \
                apt-get install -y \
                python3.11 \
                python3.11-dev \
                python3.11-distutils \
                libgl1 \
                libglib2.0-0 \
                libsm6 \
                libxrender1 \
                libxext6 \
                curl \
                python3-pip \
                && rm -rf /var/lib/apt/lists/*
    
            - kind: RUN
              value: ln -s /usr/bin/python3.11 /usr/bin/python  # Critical for Nucli0
    
            - kind: RUN
              value: pip install --upgrade pip
    
            - kind: RUN
              value: pip install msgpack nuclio_sdk
    
            # 3. Install Python packages
            - kind: WORKDIR
              value: /opt/nuclio
            - kind: RUN
              value: pip install --upgrade pip setuptools wheel
            - kind: RUN
              value: pip install gdown && gdown 'https://docs.google.com/uc?export=download&id=1a7VgH9x3guiHahFxOHRL3YOHA7VMR8rM' -O requirements.txt
            - kind: RUN
              value: pip install -r requirements.txt
    
      triggers:
        myHttpTrigger:
          numWorkers: 2
          kind: 'http'
          workerAvailabilityTimeoutMilliseconds: 300000
          attributes:
            maxRequestBodySize: 33554432 # 32MB
            port: 32755
    
      platform:
        attributes:
          restartPolicy:
            name: always
            maximumRetryCount: 3
          mountMode: volume
    ```
    
    1. CVAT despliega la función en Nuclio:
        - CVAT envía el **function.yml** y el código fuente (o referencia a una imagen Docker existente) al servidor de Nuclio.
        - Nuclio construye una imagen Docker (si es necesario) y la almacena en un registry.
        - La función se despliega como un servicio escalable:
            - El contenedor expone un endpoint que recibe solicitudes POST (o sea, de HTTP) con información específica de CVAT.
    2. CVAT invoca la función para autoetiquetado:
        - Al iniciar una tarea de autoetiquetado, CVAT envía un JSON con:
            - La imagen (en base64, como URL, o binario).
            - Metadatos (ID de tarea, número de frame, parámetros personalizados).
        - La función `handler()` procesa la imagen y devuelve un JSON con:
            - Anotaciones en formato estándar de CVAT (rectángulos, polígonos, etc.).
            - Atributos opcionales (confianza, etiquetas, etc.).
        - CVAT renderiza las anotaciones en la interfaz y las almacena en la base de datos.
    
    ### main.py
    
    - Este archivo tiene dos funciones principales: `init_context()` y `handler()`. La primera solo se llama la primera vez que (…) y la segunda se llama cada vez que se pide una inferencia al modelo en CVAT.
    - Esencialmente, esta función podría ser exactamente igual para todos los modelos que se utilicen para hacer **detección** (como Uflow).  Simplemente se recupera la imagen del event:
        
        `data = event.body
        buf = io.BytesIO(base64.b64decode(data["image"]))
        image = Image.open(buf)`
        
        - En otros tipos de modelo ([**trackers**](https://github.com/cvat-ai/cvat/blob/develop/serverless/pytorch/foolwood/siammask/nuclio/main.py) o [**interactors**](https://github.com/cvat-ai/cvat/blob/develop/serverless/pytorch/saic-vul/fbrs/nuclio/main.py)) se puede necesitar otro tipo de información en el main.
        - También podría querer recuperarse otra información de cvat, como por ejemplo el threshold.
    - Y luego se hace inferencia con el `ModelHandler()` que se inicializa y se devuelve ese resultado (en este caso se asume que la funcion `infer()` del `ModelHandler()` ya devuelve los resultados en el formato esperado por CVAT):
        
        `result = context.user_data.model.infer(image)
        
         return context.Response(body=json.dumps(result),
                headers={},
                content_type='application/json',
                status_code=200
        )`
        
    
    ```python
    import json
    import base64
    from PIL import Image
    import io
    from model_handler import ModelHandler
    import torch
    import os
    
    def init_context(context):
        context.logger.info("Init context...  0%")
    
        model = ModelHandler()
        context.user_data.model = model
    
        context.logger.info("Init context...100%")
    
    def handler(context, event):
        context.logger.info("Run Uflow model")
    
        try:
            data = event.body
            buf = io.BytesIO(base64.b64decode(data["image"]))
            image = Image.open(buf)
            context.logger.info("Image loaded successfully")
    
            result = context.user_data.model.infer(image)
    
            return context.Response(body=json.dumps(result),
                headers={},
                content_type='application/json',
                status_code=200
            )
    
        except Exception as e:
            context.logger.error(f"Error in handler: {str(e)}")
            return context.Response(body=json.dumps({"error": str(e)}),
                headers={},
                content_type='application/json',
                status_code=500
            )
    
    ```
    
    ### model_handler.py
    
    De la forma en que utilizamos el **main.py** en este caso, **model_handler.py** es el script que tiene toda la responsabilidad de procesar la imagen, inferir, y devolver el resultado en un formato esperado por CVAT. El ejemplo que se ve en este caso es de máscaras de segmentación, el caso de bounding boxes es general pero está más representado y por lo tanto es más fácil encontrar [ejemplos](https://github.com/cvat-ai/cvat/tree/develop/serverless/onnx/WongKinYiu/yolov7/nuclio).
    
    Pongo a modo de ejemplo el de Uflow pero la idea general es la misma siempre:
    
    ```python
    import torch
    
    from anomalib.data import PredictDataset
    from anomalib.engine import Engine
    from anomalib.models import Uflow
    import torch
    import cv2 as cv
    import numpy as np
    
    def to_cvat_mask(box: list, mask):
        xtl, ytl, xbr, ybr = box
        flattened = mask[ytl:ybr + 1, xtl:xbr + 1].flat[:].tolist()
        flattened.extend([xtl, ytl, xbr, ybr])
        return flattened
    
    class ModelHandler:
        def __init__(self):
            # Setup device
            self.model = Uflow()
            self.engine = Engine()
            self.ckpt_path = "model.ckpt"
    
        def resize_mask(self, mask, image):
            target_size = image.size
            return cv.resize(mask, target_size, interpolation=cv.INTER_NEAREST)
    
        def infer(self, image):
    
            images = [image]
    
            dataset = PredictDataset(
                images=images,
            )
    
            predictions = self.engine.predict(
                model= self.model,
                dataset = dataset,
                ckpt_path = self.ckpt_path,
            )
    
            if predictions is not None:
                for prediction in predictions:
                    pred_mask_dense = prediction.pred_mask.to_dense()  # Image-level anomaly mask
                    pred_mask_binary = pred_mask_dense.to(torch.uint8).squeeze(0)
                    pred_mask_numpy = pred_mask_binary.cpu().numpy()
                    resized_mask = self.resize_mask(pred_mask_numpy, image)
    
            contours, _  = cv.findContours(resized_mask, cv.RETR_EXTERNAL,
                    cv.CHAIN_APPROX_SIMPLE)
    
            results = []
            for contour in contours:
                contour = np.flip(contour, axis=1)
                if len(contour) < 3:
                    continue
    
                x_min = max(0, int(np.min(contour[:,:,0])))
                x_max = max(0, int(np.max(contour[:,:,0])))
                y_min = max(0, int(np.min(contour[:,:,1])))
                y_max = max(0, int(np.max(contour[:,:,1])))
    
                box = (x_min, y_min, x_max, y_max)
    
                cvat_mask = to_cvat_mask(box, resized_mask)
    
                results.append({
                    "confidence": None,
                    "label": "anomaly",
                    "points": contour.ravel().tolist(),
                    "mask": cvat_mask,
                    "type": "mask",
                })
    
            print('So far so good! Results obtained.')
    
            return results
    ```
    

- Como se puede ver, la función infer toma la imagen que se le pasa en el handler de **main.py,** hace la inferencia, y a partir de la linea `contours, _ = cv.findContours(…)`, simplemente se está llevando la máscara hallada por el modelo al formato tomado por cvat.

- La función `to_cvat_mask()` de [esta aplicación](https://github.com/cvat-ai/cvat/blob/develop/serverless/openvino/base/shared.py#L5) fue clave para el buen funcionamiento de esta inferencia. De manera general, se le pasa una máscara binaria (0, 1) del tamaño de la imagen junto con la bounding box que contenga a la máscara (hallada con `cv.findContours(…)`) y esta devuelve la máscara en el formato apropiado para cvat.

- Es importante destacar que la “label” y el “type” debe coincidir con una de las especificadas en la metadata de la función en **function.yml**.