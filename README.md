# Proyecto de `backend` en Python

Este proyecto es un `backend` sencillo en Python que recupera información de sitios `RSS` y la devuelve en formato `JSON`.

## Instalación en Windows

Para poder ejecutar en local este proyecto, se provee el fichero `backend.vbs`. Este fichero debe colocarse en el directorio `%USERPROFILE%\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup` de Windows.

Esto hará que el programa se ejecute al conectarse el usuario asociado a `%USERPROFILE%`.

## Instalación en Linux

En Linux, la mejor opción es crear un servicio a nivel de usuario. Seguiremos los siguientes pasos:

1. Creamos el fichero `~/.config/systemd/user/rss-backend`.service con el siguiente contenido, **modificando `%RUTA_A_RSS_BACKEND%` por la ruta correcta**.

    ```toml
    [Unit]
    Description=RSS Backend for personal startpage
    After=network-online.target

    [Service]
    Type=simple
    WorkingDirectory=%RUTA_A_RSS_BACKEND%/rss-backend
    ExecStart=/usr/bin/python3 %RUTA_A_RSS_BACKEND%/rss-backend/backend.py
    Restart=on-failure
    RestartSec=5

    [Install]
    WantedBy=default.target
    ```

2. Recargamos `systemd`:

    ```bash
    systemctl --user daemon-reload
    ```

3. Activamos el servicio para que se inicie automáticamente al iniciar sesión y, al mismo tiempo, para que se arranque en este momento (`--now`).

    ```bash
    systemctl --user enable --now rss-backend.service
    ```

4. Comprobamos que el servicio ha arrancado.

    ```bash
    systemctl --user status rss-backend.service
    ```

    La salida será similar a lo que vemos a continuación. Es importante comprobar que el servicio este en **`Active: active (running)`**.

    ```console
    systemctl --user status rss-backend.service
    ● rss-backend.service - RSS Backend for personal startpage
        Loaded: loaded (/home/fpinedas/.config/systemd/user/rss-backend.service; enabled; preset: enabled)
        Active: active (running) since Mon 2026-09-21 19:40:28 CEST; 30min ago
    Main PID: 202870 (python3)
        Tasks: 3 (limit: 16827)
        Memory: 92.8M (peak: 135.9M)
            CPU: 13.132s
        CGroup: /user.slice/user-1000.slice/user@1000.service/app.slice/rss-backend.service
                ├─202870 /usr/bin/python3 /home/fpinedas/Programación/rss-backend/backend.py
                └─202871 /usr/bin/python3 /home/fpinedas/Programación/rss-backend/backend.py

    ```

    Podemos seguir en tiempo real los mensajes que produce el servicio con el siguiente comando.

    ```bash
    journalctl --user -u rss-backend.service -f
    ```

## Instalación (`deploy`) en nube (`Render`)

Además de en local (ya sea Windows o Linux), este `backend` puede ser ejecutado en la nube, mediante el proveedor `Render`.

Una vez que se haya hecho `commit` en git, se realizará un despliegue automático de este proyecto en la nube. No obstante, si este despliegue automático falla (de lo cuál nos enteraremos vía correo electrónico), deberemos seguir los siguientes pasos:

1. Acceder a nuestro `dashboard` de `Render` en la dirección web `https://dashboard.render.com/`, mediante correo electrónico y contraseña.
2. En la opción `Projects` (indicada por la flecha roja), seleccionamos el proyecto `rss-backend` (mostrado dentro del cuadro rojo).
![Dashboard de Render](./img/Render_dashboard.png)
3. Una vez dentro de la pantalla del proyecto seleccionado, en la parte derecha desplegamos la opción `Manual Deploy` y seleccionamos la opción `Deploy Latest Commit`.
![Proyecto `rss-backend`](./img/rss-backend_project.png)
4. Por último, para comprobar el resultado del despliegue, dentro de la pantalla del proyecto podremos ver los log's en la parte inferior, bajo el título `DEPLOY`. Podremos hacer "click" en los número de despliegue para ver los detalles.

## Estructura del proyecto

```bash
rss-backend/
├── backend.py
├── backend.vbs
├── README.md
├── requirements.txt
└── rss-backend.service
```
