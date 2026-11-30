---
icon: lucide/laptop-minimal-check
---
# :lucide-laptop-minimal: Mi "setup" 
   27/nov/26
!!! note "Leer primero"
    Esta es mi experiencia personal, no una recomendación directa para todos.
    Lo que funciona mejor para mí depende de mi modelo de amenazas y de mi tolerancia a la fricción.    

## :simple-grapheneos: Graphene OS - Pixel 7

Graphene OS, el sistema operativo móvil más seguro y privado disponible hoy en día. Comencé a usar GrapheneOS a mediados de 2025 en un Pixel 7 usado que conseguí exclusivamente para instalar este sistema. Hoy lo utilizo como mi teléfono principal y le he tomado mucho cariño, aunque planeo cambiar a un Pixel 8 o superior (y si tienes pensado probar GrapheneOS, te recomiendo lo mismo), ya que el Pixel 7 carece de MTE (Memory Tagging Extension) y su ciclo de soporte oficial está cerca de terminar.

**Funciones interesantes que tiene GrapheneOS y que otros sistemas operativos basados en AOSP no ofrecen**

   -[:simple-googleplay:]**Sandboxed y opcionales servicios de Google:** Una de las primeras cosas que me gustó de GrapheneOS es que te permite elegir si quieres usar o no los servicios de Google y la Play Store; y si los necesitas o decides usarlos, se instalan como cualquier otra aplicación, es decir, sin privilegios elevados del sistema. 

!!! tip 
    A menos que tu modelo de amenazas exija evitarla, recomiendo usar Google Play Store: es una de las tiendas de aplicaciones más seguras que puedes utilizar. Algún día hablaré sobre por qué no todo lo que viene de Google es realmente malo.

   -[:lucide-shredder:]**Duress PIN/Password:** Esta es una función muy interesante (y si sigues de cerca estos temas, probablemente ya hayas escuchado noticias sobre ella) que te permite configurar un PIN o contraseña secundaria. Al ingresarla, el teléfono borra todos tus datos de forma irreversible, lo que en determinadas situaciones puede ser un último recurso crucial.

   -[:simple-googlechrome:]**Vanadium:** ¿De verdad necesita presentación? La mejor descripción de este navegador la da el propio proyecto: «Vanadium es una variante endurecida de Chromium que ofrece mayor privacidad y seguridad, de forma similar a como GrapheneOS se compara con AOSP». En mi opinión (y en la de muchos otros), es el mejor navegador móvil que puedes tener.

**Desventajas de GOS como sistema de uso diario.**

   -[:lucide-landmark:]**Apps bancarias:** Normalmente, cuando alguien en línea recomienda GrapheneOS, lo primero que se cuestiona o pregunta es la compatibilidad con las apps bancarias. En mi caso esto no ha sido un problema, ya que mis bancos funcionan perfectamente en GrapheneOS. Ahora bien, hay que dejar en claro que si tu aplicación bancaria no funciona en GrapheneOS, no es culpa del proyecto, sino que está bloqueada explícitamente por el propio banco (por ejemplo, mediante restricciones de Play Integrity). En mi experiencia, la única aplicación que no puedo usar es la de mi bróker; sin embargo, tras enviarles un correo me comentaron que no fue intencional y que ya están trabajando para solucionarlo (al menos por ahora puedo operarlo desde su versión web sin problemas). 

## :simple-qubesos: Qubes OS - Thinkpad T480s

Qubes OS es un sistema operativo cuya arquitectura completa se basa en el principio de seguridad mediante compartimentación, utilizando máquinas virtuales aisladas llamadas qubes. Dos de los tipos principales de máquinas virtuales son las TemplateVMs (plantillas) y las AppVMs. Las AppVMs se basan en una plantilla; sin embargo, una AppVM no puede escribir ni modificar su plantilla subyacente, ya que solo los cambios realizados directamente dentro de la plantilla se propagan a las AppVMs basadas en ella. Este diseño garantiza que, si una AppVM resulta comprometida, no pueda infectar la plantilla ni comprometer otras AppVMs que compartan esa misma base. Actualmente uso Qubes OS como mi sistema principal en una ThinkPad T480s, equipo que planeo reemplazar en unos meses por un modelo más reciente que aún reciba actualizaciones de firmware, aunque originalmente la elegí porque funciona out of the box (sin configuraciones adicionales) con Qubes.

**Interesting Features and Implementations of Qubes OS**

   -[:lucide-hard-drive:]**Templates y AppVMs ultra ligeras:** A diferencia de VirtualBox (donde clonar una máquina duplica todo el sistema operativo), Qubes separa el software de tus datos. Múltiples VMs comparten una misma plantilla de solo lectura, por lo que tener diez entornos aislados apenas ocupa en disco el espacio de tus archivos personales. Aunque muchos hipervisores de tipo 2 sí permiten lograr algo similar (mediante clones enlazados o instantáneas), configurarlo y mantenerlo no es tan sencillo ni viene integrado de forma nativa.
   
   -[:lucide-shield-check:]**Portapapeles global con "aduana":** Cada máquina virtual tiene su propio portapapeles aislado, lo que impide que el malware en un qube espíe lo que copias en otro. Para transferir texto entre ellos, debes usar explícitamente una combinación de teclas específica (Ctrl + Shift + C / Ctrl + Shift + V), la cual vacía automáticamente el búfer global inmediatamente después de pegarlo.

**Desventajas y limitaciones de Qubes OS**

   -[:lucide-book-search:]**Curva de aprendizaje pronunciada y soporte limitado:** Si algo sale mal en VirtualBox, por lo general puedes solucionarlo mediante una interfaz gráfica amigable o simplemente reinstalando el programa. En Qubes OS, resolver errores de red, problemas con dispositivos USB o actualizaciones fallidas suele requerir un manejo sólido de la terminal de Linux y comprender su arquitectura interna de permisos. En lo personal, aunque llevo casi un año usando Qubes, todavía me considero un principiante.

## :lucide-lock-keyhole: Secureblue - Dell Inspiron 3515

Secureblue es un sistema operativo basado en Linux enfocado en la seguridad para escritorios y servidores. Su objetivo es llevar al máximo la seguridad que Linux puede ofrecer; dado que las distribuciones tradicionales de Linux carecen de muchas mitigaciones modernas y funciones de seguridad, Secureblue busca reducir esa brecha y mitigar las vulnerabilidades a las que suele enfrentarse un usuario de Linux. En lo personal, lo veo como el «hermano menor» de GrapheneOS: aunque no alcanza el mismo nivel de seguridad arquitectónica que su hermano mayor, en comparación con otros sistemas de escritorio basados en Linux hace un esfuerzo real por endurecer el sistema. Como dice el propio proyecto: "Secureblue se recomienda para quienes buscan primero Linux y en segundo lugar seguridad".

**Funciones interesantes de Secureblue que otros sistemas Linux de escritorio no tienen (o que la mayoría no incluyen):**

   -[:simple-googlechrome:] **Trivalent:** Al igual que GrapheneOS, Secureblue tiene su propio navegador (el cual, como mencioné en mi entrada sobre GrapheneOS, es uno de los mejores navegadores que puedes usar en un escritorio Linux) y está inspirado en Vanadium.

   -[:lucide-shield-check:] **Seguridad por default y hardening out-of-the-box:** En lo personal, esto es lo que más me gusta de Secureblue: en comparación con la mayoría de los sistemas operativos basados en Linux, te permite aplicar un endurecimiento adicional (encima de lo que ya incluye de fábrica) sin tener que invertir horas investigando y probando. Muchas veces basta con un solo comando.
