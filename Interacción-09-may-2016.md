**Fecha:** 09 mayo 2016

**Participantes:** Moacir Moda, Tania Flores, Carla Saenz e Renato Murasaki

**Sprint:** https://github.com/bireme/proethos2/issues?q=milestone%3A"Sprint+-+May+1"

**Proximas UE:** #34, #6, #5

**Principales conclusiones:**
- Presentadas las funcionalidades que no pudieron ser enseñadas en el ultimo sprint:
 - #93 - Guardar una cópia del PDF generado en momento de la sumisión - OK
 - #92 - Bajo "Team", debe poder cambiarse el contacto principal. La persona que somete el protocolo no deberia ser la que queda de contacto principal por siempre. Aún hay un error en el script AJAX que trae la lista de usuarios cadastrados para elegir el nuevo contacto principal
 - #90 - El prefijo del ID # sera editable para que cada comite pueda configurarlo con sus propios siglas y/o numeros - OK
 - #88 - Implementar el mockup 'comite-pesquisa-do-comite.php' - OK
 - #86 - Implementar generación de PDF  - OK
 - #78 - Criar botão para gerar um PDF no mockup 'ver-submissao.php' - OK
- Ha sido implementado un manejo de excepción si hay un error en la librería de generación de archivos PDF. Fue presentado por Moacir la posibilidad de permitir la continuidad del flujo de envío del protocolo, mismo sin lograr generar el PDF. Eso puede generar un problema de inconsistencia documental, teniendo en cuenta la necesidad de asociar al protocolo el documento PDF con los campos que fueron llenados en el envío. - Mejor paralisar el proceso si hay un error de generación de PDF solicitando que el usuario contacte el Administrador del Sistema.
- Carla ha solicitado generar el PDF con los contenidos de los archivos adjuntos. - Necesidad de estudiar librerías que permiten hacer eso y limitar los envios de archivos en el formato PDF.
- El tema de generación del PDF será retomado más adelante y por ahora el cambio será en tambien asociar en los metadatos de los archivos adjuntos el ID del protocolo para saber cuando el mismo fue enviado.