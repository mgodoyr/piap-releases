[Español](README.es.md) | [English](README.md) | [Português](README.pt.md)

# piap desktop

Versiones de la app de escritorio **piap**, publicadas por PRAGMATICO SpA. Este repositorio solo contiene las notas de
cada versión y sus archivos: el código fuente no está aquí. Sitio web: https://piap.io - Soporte: support@piap.io

| Sistema | Archivo |
| --- | --- |
| Windows 10/11 (Intel/AMD) | `piap-Windows-x64.zip` |
| Windows 11 en ARM | `piap-Windows-arm64.zip` |
| macOS, chip Apple (M1 o posterior) | `piap-macOS-arm64.zip` |
| macOS, Intel | `piap-macOS-intel.zip` |
| Linux x86_64 | `piap.AppImage`, `piap_amd64.deb` (Debian/Ubuntu), `piap.x86_64.rpm` (Fedora/RHEL/openSUSE) |

Los nombres de los archivos son los mismos en todas las versiones. `SHA256SUMS` lista la huella SHA-256 de cada archivo y
`latest.json` describe la versión más reciente (también se mantiene en la rama `main` de este repositorio).

## Acerca de piap

piap es la app de escritorio de la red piap: envías pedidos a la red y ves las respuestas. Si lo activas, también
atiende pedidos de otras personas con la capacidad de tu ordenador (viene apagado).

- **Permisos:** internet para hablar con la red; el llavero del sistema para guardar tus claves (piap no las envía a
  sus servidores); una carpeta propia para su configuración. No necesita permisos de administrador para funcionar, no
  se inicia sola y no modifica otros programas. Junto al programa van dos componentes de código abierto que usa el nodo
  de la red: `peer` (Hyperledger Fabric) y `cloudflared` (Cloudflare).
- **Avisos del sistema:** mientras una versión diga "sin firmar" en sus notas, Windows puede mostrar SmartScreen
  ("Más información" y "Ejecutar de todas formas") y macOS puede decir que no puede comprobar al desarrollador (clic
  derecho sobre piap, "Abrir"). El aviso se debe a la falta de firma, no a que se haya encontrado algo malo. Las
  versiones firmadas llevan la firma de PRAGMATICO SpA (Authenticode en Windows; Developer ID y notarización en macOS).
- **Comprobar el archivo:** calcula su huella y compárala con `SHA256SUMS` de la misma versión.

## Verificar

```sh
# Windows (PowerShell or cmd)
certutil -hashfile piap-Windows-x64.zip SHA256
# macOS
shasum -a 256 piap-macOS-arm64.zip
# Linux
sha256sum --ignore-missing -c SHA256SUMS
```
