# MCB Informática — Portfolio técnico (Etapa 2)

Portfolio estático del Proyecto de Fin de Ciclo ASIR (2023/2025), elaborado a partir de la memoria, la presentación y los archivos de código proporcionados.

## Publicación
GitHub Pages se configura en **Settings → Pages → Deploy from a branch → main → /(root)**.

## Estructura
- `index.html`: portfolio y navegación por secciones.
- `styles.css`: diseño responsive y galería.
- `script.js`: menú móvil.
- `assets/arquitectura-red.svg`: diagrama vectorial reconstruido a partir de la tabla de direccionamiento.
- `assets/evidencias/`: capturas extraídas de la memoria PDF.

## Evidencias incorporadas
- Configuración de máquinas VirtualBox (pfSense, Ubuntu Server y Windows Server).
- Reglas LAN, DMZ y WAN de pfSense, y redirección NAT.
- Diagnóstico DNS en pfSense y consulta `nslookup` desde Windows 10.
- Consola de directivas de grupo y unión de Ubuntu al dominio con `realm`.
- Grupo de almacenamiento y volumen espejo.
- Página pública, login y listado de productos de la intranet.

Las capturas son originales de la memoria final entregada. Se han convertido a WebP y optimizado para carga web, sin modificar la información que muestran.

## Hallazgos a verificar antes de reproducir o desplegar el laboratorio
1. La tabla de direccionamiento asigna Ubuntu Server `10.0.1.10` y Windows Server `10.0.2.10`; otros anexos muestran el DNS de dominio en `10.0.1.2`, NAT hacia `10.0.2.2` y pantallas web con `10.0.0.2`.
2. El XML/captura de reglas incluye permiso DMZ → LAN, mientras que la sección de verificación de la memoria afirma que el acceso desde DMZ a LAN estaba bloqueado.
3. La memoria menciona Windows Server 2022 en el resumen y Windows Server 2012/2012 R2 en requisitos, implementación y anexos.

Estos conflictos se han señalado expresamente. No se ha inventado una configuración definitiva. Las direcciones mostradas en el diagrama corresponden a la tabla de diseño de la memoria.

## Seguridad y alcance
- No se incluyen credenciales, ficheros de conexión, volcados SQL completos ni configuraciones completas del firewall.
- Los ejemplos de código son extractos seleccionados y adaptados; el ejemplo de promoción de AD utiliza entrada segura para la contraseña DSRM en lugar del marcador fijo del script original.
- La galería representa documentación histórica del proyecto, no una prueba repetida ahora. Las máquinas virtuales todavía no están disponibles.
- GitHub Pages sirve este portfolio estático; no ejecuta la intranet PHP/MySQL ni las máquinas virtuales.
