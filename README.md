# Termux Lab en Android

Documentacion inicial para reutilizar un telefono Android antiguo como entorno liviano de programacion y experimentos, usando Termux, code-server, Python y Git.

La idea del proyecto es convertir un dispositivo que ya no se usa como telefono principal en una maquina de pruebas accesible desde la computadora, sin depender demasiado de la pantalla fisica del equipo.

## Hardware y contexto

- Dispositivo: telefono Android antiguo.
- Estado: pantalla rota, danada o dificil de usar.
- Objetivo inicial: programar en Python, usar Git y hacer pequenos experimentos desde Termux.
- Interfaz de trabajo: `scrcpy` para controlar/ver el telefono desde la computadora y `code-server` para usar VS Code en el navegador.

## Que esperar de este entorno

Termux permite trabajar en Android con un entorno parecido a Linux. Para aprender y experimentar es muy util, pero no es exactamente una distribucion Linux completa.

Cosas que deberian funcionar bien:

- Python, `pip` y entornos virtuales.
- Git, SSH, `curl`, `wget` y herramientas de terminal.
- Scripts, pequenos servidores locales, APIs de prueba y automatizaciones simples.
- code-server para editar desde el navegador con una experiencia similar a VS Code.

Limitaciones normales:

- Android no usa la misma estructura interna que una distro Linux clasica.
- No hay `systemd` ni servicios tradicionales de Linux.
- Algunos paquetes de Python con dependencias nativas pueden fallar si se instalan solo con `pip`.
- Conviene instalar primero paquetes disponibles en Termux con `pkg`.
- Docker y contenedores suelen no estar disponibles en Android sin root, kernel compatible y configuracion adicional.
- El rendimiento depende mucho del hardware del telefono.
- Android puede pausar o cerrar procesos si aplica ahorro de bateria.

Para este repo, la forma correcta de pensarlo es: laboratorio Linux-like sobre Android, ideal para aprender, probar ideas y reutilizar hardware.

## Privacidad del repo

Como este repo puede ser publico, evitar incluir:

- Modelo exacto del telefono si no es necesario.
- Numeros de serie, capturas con datos personales o nombres de redes Wi-Fi.
- IPs reales de redes propias.
- Tokens, claves SSH privadas, contrasenas o archivos de configuracion sensibles.

## Requisitos

En el telefono:

- Termux instalado desde F-Droid.
- Conexion real a internet para instalar paquetes con `pkg`.
- Depuracion USB habilitada y autorizada, si se va a usar `scrcpy` o `adb`.

En la computadora:

- `scrcpy` instalado.
- `adb` disponible, normalmente incluido con Android Platform Tools o instalado junto con scrcpy segun el sistema.
- Cable USB funcional.

## 1. Instalar Termux

Instalar Termux desde F-Droid:

https://f-droid.org/packages/com.termux/

Es importante usar la version de F-Droid, no una version vieja de Play Store.

## 2. Actualizar Termux

Abrir Termux y actualizar los paquetes base:

```bash
pkg update && pkg upgrade -y
```

Si el telefono no tiene internet, este paso va a fallar aunque `localhost` funcione, porque `localhost` solo apunta al propio Android.

## 3. Instalar el repositorio TUR

`code-server` se instala desde TUR, el Termux User Repository:

```bash
pkg install tur-repo -y
```

## 4. Instalar code-server

Instalar VS Code para navegador:

```bash
pkg install code-server -y
```

## 5. Ejecutar code-server

Iniciar el servidor:

```bash
code-server --bind-addr 0.0.0.0:8080 --auth none
```

Mientras ese comando siga corriendo, VS Code queda disponible en el puerto `8080`.

Para detenerlo:

```bash
Ctrl+C
```

Nota de seguridad: `--auth none` deja code-server sin login. Esta configuracion esta bien para pruebas locales o una red confiable, pero no conviene exponer ese puerto a internet ni a una red publica.

## 6. Acceder desde el telefono

Desde el navegador del propio telefono:

```text
http://localhost:8080
```

Si la pantalla esta rota o no se puede usar comodamente, se puede abrir y controlar el navegador usando `scrcpy` desde la computadora.

## 7. Acceder y controlar desde la computadora con scrcpy

Conectar el telefono por USB y ejecutar en la computadora:

```bash
scrcpy --turn-screen-off -K
```

Que hace cada opcion:

- `--turn-screen-off`: mantiene apagada la pantalla fisica del telefono mientras se refleja la imagen en la computadora.
- `-K`: usa teclado UHID, equivalente a `--keyboard=uhid`; ayuda a usar el teclado fisico de la computadora y evita que el teclado virtual moleste.

Con la ventana de scrcpy abierta, se puede manejar el telefono aunque la pantalla fisica no sea usable.

## 8. Acceder a code-server desde el navegador de la computadora

Hay dos formas comodas.

### Opcion A: por la misma red Wi-Fi

Si el telefono y la computadora estan en la misma red, buscar la IP del telefono y abrir:

```text
http://IP_DEL_TELEFONO:8080
```

Por ejemplo:

```text
http://192.168.1.xxx:8080
```

En Termux se puede intentar ver la IP con:

```bash
ip -4 addr show wlan0
```

### Opcion B: por USB con adb forward

Si se prefiere acceder por USB desde la computadora:

```bash
adb forward tcp:8080 tcp:8080
```

Luego abrir en el navegador de la computadora:

```text
http://localhost:8080
```

Esta opcion evita depender de la IP del telefono.

## 9. Instalar Python en Termux

Desde la terminal de Termux o desde la terminal integrada de code-server:

```bash
pkg update && pkg upgrade -y
pkg install python python-pip -y
```

Verificar:

```bash
python --version
pip --version
```

## 10. Primer programa en Python

Crear una carpeta de proyectos:

```bash
mkdir -p ~/proyectos/hola-python
cd ~/proyectos/hola-python
```

Crear un archivo `hola.py`:

```python
print("Hola desde Termux")
```

Ejecutarlo:

```bash
python hola.py
```

## 11. Usar entorno virtual

Para evitar romper paquetes del sistema de Termux, conviene usar un entorno virtual por proyecto:

```bash
python -m venv .venv
source .venv/bin/activate
```

Cuando aparezca `(.venv)` al inicio de la linea, el entorno virtual esta activo.

Instalar librerias dentro del entorno:

```bash
pip install requests
```

Ejecutar el programa:

```bash
python hola.py
```

Salir del entorno virtual:

```bash
deactivate
```

## 12. Sobre pip en Termux

Evitar actualizar `pip` globalmente asi:

```bash
python -m pip install --upgrade pip
```

En Termux es mejor actualizar Python y pip desde los paquetes del sistema:

```bash
pkg upgrade
pkg install python-pip
```

Para librerias pesadas, probar primero paquetes de Termux:

```bash
pkg install python-numpy python-pillow
```

Si no existe el paquete en Termux, instalar con `pip` dentro de un entorno virtual:

```bash
pip install nombre_del_paquete
```

## 13. Instalar Git en Termux

Instalar Git y OpenSSH:

```bash
pkg install git openssh -y
```

Verificar:

```bash
git --version
ssh -V
```

Configurar nombre y email. Usar datos genericos o los mismos que se usen en GitHub:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-email@example.com"
```

Ver la configuracion:

```bash
git config --global --list
```

Para trabajar con GitHub, conviene usar SSH o un token personal. No guardar tokens, claves privadas ni contrasenas dentro del repo.

## Estructura sugerida del repo

```text
.
|-- README.md
|-- examples/
|   `-- hola.py
`-- .gitignore
```

## Comandos rapidos

Actualizar Termux:

```bash
pkg update && pkg upgrade -y
```

Instalar code-server:

```bash
pkg install tur-repo -y
pkg install code-server -y
```

Ejecutar code-server:

```bash
code-server --bind-addr 0.0.0.0:8080 --auth none
```

Controlar el telefono desde la computadora:

```bash
scrcpy --turn-screen-off -K
```

Instalar Python:

```bash
pkg install python python-pip -y
```

Crear entorno virtual:

```bash
python -m venv .venv
source .venv/bin/activate
```

Instalar Git:

```bash
pkg install git openssh -y
```

## Troubleshooting

### Termux muestra errores al instalar paquetes

Revisar que el telefono tenga internet real. Que `localhost:8080` abra no significa que el telefono tenga salida a internet.

### code-server no abre desde la computadora

- Confirmar que `code-server` siga corriendo en Termux.
- Confirmar que el puerto sea `8080`.
- Si se usa Wi-Fi, revisar la IP del telefono.
- Si se usa USB, ejecutar otra vez:

```bash
adb forward tcp:8080 tcp:8080
```

### scrcpy no detecta el telefono

- Revisar cable USB.
- Confirmar que la depuracion USB este habilitada.
- Confirmar que la computadora este autorizada en Android.
- Probar:

```bash
adb devices
```

### Algunas extensiones de VS Code no instalan

En Android/code-server algunas extensiones pueden fallar porque detectan una plataforma no soportada o tienen dependencias nativas. En ese caso conviene probar extensiones web o instalar archivos `.vsix` manualmente.

## Referencias

- Termux en F-Droid: https://f-droid.org/packages/com.termux/
- code-server en Termux: https://coder.com/docs/code-server/termux
- Termux User Repository: https://github.com/termux-user-repository/tur
- Package management en Termux: https://github.com/termux/termux-packages/wiki/package-management
- scrcpy keyboard/UHID: https://scrcpyapp.org/en/guides/keyboard/
- scrcpy turn screen off: https://scrcpyapp.org/en/guides/device/
