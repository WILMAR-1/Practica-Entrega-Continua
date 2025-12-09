# Practica Entrega Continua

Esta es una aplicación web "Hola Mundo" en Python usando Flask, containerizada con Docker.

## Requisitos

- Docker instalado

## Construir y ejecutar la imagen

1.  **Construir la imagen de Docker:**

    ```bash
    docker build -t hola-mundo-app .
    ```

2.  **Ejecutar el contenedor:**

    ```bash
    docker run -p 5000:5000 hola-mundo-app
    ```

    La aplicación estará disponible en `http://localhost:5000`.

## Subir la imagen a Docker Hub

1.  **Iniciar sesión en Docker Hub:**

    ```bash
    docker login
    ```

2.  **Etiquetar la imagen:**

    Reemplaza `<tu-usuario-de-dockerhub>` con tu nombre de usuario de Docker Hub.

    ```bash
    docker tag hola-mundo-app <wilmargc>/hola-mundo-app
    ```

3.  **Subir la imagen:**

    ```bash
    docker push <tu-usuario-de-dockerhub>/hola-mundo-app
    ```
