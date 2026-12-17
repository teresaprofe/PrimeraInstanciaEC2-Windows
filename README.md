# Práctica: primera instancia EC2 Windows Server en AWS Academy

Dec 2, 2026 · @Profesor Teresa

En esta práctica vas a entrar en AWS Academy, arrancar el laboratorio y crear tu primer servidor Windows en la nube de Amazon. Al terminar te conectarás a él por escritorio remoto como si estuviera delante de ti.

**Índice**

- [Objetivos](#objetivos)
- [Antes de empezar](#antes-de-empezar)
- [Parte 1. Entrar en AWS Academy y arrancar el laboratorio](#parte-1-entrar-en-aws-academy-y-arrancar-el-laboratorio)
- [Parte 2. Lanzar la instancia EC2 con Windows Server](#parte-2-lanzar-la-instancia-ec2-con-windows-server)
- [Parte 3. Conectarse por escritorio remoto (RDP)](#parte-3-conectarse-por-escritorio-remoto-rdp)
- [Parte 4. Detener los recursos y cerrar el laboratorio](#parte-4-detener-los-recursos-y-cerrar-el-laboratorio)
- [Entregables](#entregables)
- [Criterios de evaluación](#criterios-de-evaluación)
- [Preguntas de reflexión](#preguntas-de-reflexión)

## Objetivos

Al terminar la práctica serás capaz de:

- Acceder a AWS Academy y arrancar y detener una sesión del Learner Lab.
- Moverte por la consola de AWS y localizar el servicio EC2.
- Lanzar una instancia EC2 con Windows Server eligiendo AMI, tipo de instancia, par de claves y grupo de seguridad.
- Obtener la contraseña de administrador de la instancia a partir del par de claves.
- Conectarte a la instancia por escritorio remoto (RDP).
- Detener los recursos para no gastar crédito del laboratorio.

## Antes de empezar

Necesitas lo siguiente:

- Haber aceptado la invitación al curso de AWS Academy que te llegó por correo y tener tu usuario y contraseña.
- Un cliente de escritorio remoto: en Windows ya viene instalado (Conexión a Escritorio remoto, `mstsc`); en Linux puedes usar Remmina; en macOS, Windows App de Microsoft.
- Una carpeta en tu equipo para guardar los ficheros de la práctica.

Conceptos que vas a usar:

| Concepto | Qué es |
| --- | --- |
| Learner Lab | Entorno de AWS Academy con una cuenta real de AWS y un crédito limitado para practicar. |
| EC2 | Servicio de AWS para crear máquinas virtuales, llamadas instancias. |
| AMI | Imagen con el sistema operativo desde la que se crea la instancia. |
| Tipo de instancia | Tamaño de la máquina: núcleos de CPU y memoria RAM. |
| Par de claves | Clave pública y privada. En Windows sirve para descifrar la contraseña de administrador. |
| Grupo de seguridad | Cortafuegos virtual que decide qué tráfico entra en la instancia. |
| RDP | Protocolo de escritorio remoto de Microsoft. Usa el puerto TCP 3389. |

**Importante:** el crédito del laboratorio es limitado y compartido durante todo el curso. Detén siempre la instancia y el laboratorio al terminar.

## Parte 1. Entrar en AWS Academy y arrancar el laboratorio

1. Abre el navegador, entra en [awsacademy.instructure.com](https://awsacademy.instructure.com) e inicia sesión con tu cuenta de alumno.
2. En el **Panel de control** (Dashboard), entra en el curso del Learner Lab que te ha asignado el profesorado.
3. Ve a **Módulos** y abre **Launch AWS Academy Learner Lab**. La primera vez tendrás que aceptar las condiciones de uso.
4. Pulsa **Start Lab**. Espera a que el círculo junto a la palabra **AWS** pase de rojo a verde. Puede tardar unos minutos.
5. Fíjate en el panel superior: muestra el tiempo que le queda a la sesión y el crédito gastado y disponible.
6. Pulsa **AWS Details** y después **Download PEM**. Se descargará el fichero `labsuser.pem`. Guárdalo en tu carpeta de la práctica: lo necesitarás en la parte 3.
7. Pulsa sobre **AWS** (con el círculo en verde). Se abrirá la consola de AWS en otra pestaña.
8. Comprueba arriba a la derecha que la región es **EE. UU. Este (Norte de Virginia)**, `us-east-1`. Trabaja siempre en esa región.

**Captura 1:** el Learner Lab con el círculo en verde y el crédito visible.

**Captura 2:** la consola de AWS con la región `us-east-1` seleccionada.

## Parte 2. Lanzar la instancia EC2 con Windows Server

1. En la barra de búsqueda de la consola escribe `EC2` y entra en el servicio.
2. En el menú de la izquierda pulsa **Instancias** y después **Lanzar instancias**.
3. Configura la instancia con estos valores:

| Apartado | Valor |
| --- | --- |
| Nombre | `WS-apellido-nombre` (por ejemplo, `WS-garcia-lucia`) |
| AMI (Inicio rápido) | Windows · **Microsoft Windows Server 2022 Base** · 64 bits (x86) |
| Tipo de instancia | `t3.medium` (2 vCPU, 4 GiB de RAM) |
| Par de claves | `vockey` |
| Red | VPC y subred por defecto, con **Asignar automáticamente la IP pública** activado |
| Grupo de seguridad | Crear uno nuevo llamado `SG-RDP-apellido` |
| Regla de entrada | Tipo **RDP**, protocolo TCP, puerto 3389, origen **Mi IP** |
| Almacenamiento | 30 GiB gp3 (el valor por defecto) |

4. Revisa el **Resumen** de la derecha y pulsa **Lanzar instancia**.
5. Pulsa **Ver todas las instancias**. Espera a que el estado sea **En ejecución** y la comprobación de estado indique **2/2 comprobaciones superadas**.
6. Selecciona tu instancia y anota en la memoria su **ID**, su **dirección IPv4 pública** y su **DNS público**.

Windows tarda entre 4 y 10 minutos en arrancar del todo. Aprovecha para contestar las preguntas de reflexión.

**Captura 3:** el resumen de la instancia justo antes de lanzarla.

**Captura 4:** la lista de instancias con la tuya en ejecución y 2/2 comprobaciones superadas.

**Captura 5:** las reglas de entrada del grupo de seguridad `SG-RDP-apellido`.

## Parte 3. Conectarse por escritorio remoto (RDP)

1. Selecciona tu instancia y pulsa **Conectar**. Elige la pestaña **Cliente RDP**.
2. Pulsa **Descargar archivo de escritorio remoto** y guárdalo en tu carpeta de la práctica.
3. Pulsa **Obtener contraseña**. Si aparece un aviso de que aún no está disponible, espera unos minutos más: Windows todavía se está configurando.
4. Pulsa **Cargar archivo de clave privada**, elige el fichero `labsuser.pem` que descargaste en la parte 1 y pulsa **Descifrar contraseña**.
5. Copia la contraseña que aparece. El usuario es `Administrator`.
6. Abre el fichero `.rdp` descargado (o tu cliente RDP con la IP pública de la instancia), introduce el usuario y la contraseña y acepta el aviso del certificado.
7. Ya dentro de Windows Server, abre **Administrador del servidor** y una ventana de **Símbolo del sistema**. Ejecuta `hostname` e `ipconfig`.

La IP que muestra `ipconfig` es privada y no coincide con la IP pública que usaste para conectarte. Explícalo en la pregunta 3.

**Captura 6:** la ventana de obtener contraseña con la contraseña ya descifrada (tapa la contraseña).

**Captura 7:** el escritorio de Windows Server con el Administrador del servidor y la salida de `hostname` e `ipconfig`.

**Si no conecta, revisa en este orden:**

- La instancia está **En ejecución** con 2/2 comprobaciones superadas.
- El grupo de seguridad permite el puerto 3389 desde tu IP. Si has cambiado de red (casa, móvil), vuelve a poner **Mi IP** en la regla.
- Usas la IP pública, no la privada. La IP pública cambia cada vez que detienes y arrancas la instancia.
- La red del centro no bloquea el puerto 3389 de salida. Si lo bloquea, avisa al profesorado.

## Parte 4. Detener los recursos y cerrar el laboratorio

1. Cierra la sesión de escritorio remoto.
2. En la consola de EC2, selecciona tu instancia y elige **Estado de la instancia > Detener instancia**. Espera a que el estado sea **Detenida**.
3. Vuelve a la pestaña del Learner Lab y pulsa **End Lab**. Confirma y espera a que el círculo vuelva a rojo.

No termines (elimines) la instancia salvo que el profesorado lo indique: la usarás en prácticas posteriores. Una instancia detenida no gasta horas de cómputo, aunque su disco sí consume algo de crédito.

Si no pulsas **End Lab**, la sesión se cierra sola al agotarse su tiempo y AWS Academy detiene las instancias. Al volver a pulsar **Start Lab** otro día, las instancias que estaban en marcha arrancan de nuevo.

**Captura 8:** la instancia en estado **Detenida**.

## Entregables

Entrega un único PDF llamado `P-EC2-Windows-apellido-nombre.pdf` con:

- Portada con tu nombre, grupo y fecha.
- Las 8 capturas numeradas, cada una con una frase que explique qué muestra.
- El ID, la IPv4 pública y el DNS público de tu instancia.
- Las respuestas a las preguntas de reflexión.

No incluyas nunca la contraseña de administrador ni el contenido del fichero `labsuser.pem`.

## Criterios de evaluación

La práctica se califica sobre 10 puntos.

| Criterio | Evidencia | Puntos |
| --- | --- | --- |
| Instancia lanzada con la configuración pedida y datos anotados | Capturas 3 y 4 | 3 |
| Contraseña obtenida y conexión RDP correcta | Capturas 6 y 7 | 2 |
| Grupo de seguridad con RDP limitado a tu IP | Captura 5 | 1,5 |
| Respuestas a las preguntas de reflexión | Memoria | 1,5 |
| Acceso al Learner Lab y consola en `us-east-1` | Capturas 1 y 2 | 1 |
| Instancia detenida y laboratorio cerrado | Captura 8 | 1 |
| **Total** |  | **10** |

Una memoria sin capturas propias, o con la contraseña o la clave privada visibles, se considera no apta.

## Preguntas de reflexión

Responde cada pregunta en 3 a 5 líneas.

1. ¿Para qué sirve el fichero `labsuser.pem` en una instancia Windows? ¿Qué pasaría si lo perdieras?
2. ¿Por qué es más seguro poner **Mi IP** como origen de la regla RDP que `0.0.0.0/0`?
3. ¿Por qué la IP que muestra `ipconfig` dentro del servidor no es la misma que la IP pública que usaste para conectarte?
4. ¿Qué diferencia hay entre **detener** y **terminar** una instancia? ¿Qué le pasa a la IP pública en cada caso?
5. ¿Por qué crees que se ha elegido `t3.medium` y no un tipo más pequeño como `t3.micro` para Windows Server?
