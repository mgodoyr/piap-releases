[Español](README.es.md) | [English](README.md) | [Português](README.pt.md)

# piap desktop

Releases of the **piap** desktop app, published by PRAGMATICO SpA. This repository only holds release notes and the
files of each version: the source code is not here. Website: https://piap.io - Support: support@piap.io

| System | File |
| --- | --- |
| Windows 10/11 (Intel/AMD) | `piap-Windows-x64.zip` |
| Windows 11 on ARM | `piap-Windows-arm64.zip` |
| macOS, Apple chip (M1 or later) | `piap-macOS-arm64.zip` |
| macOS, Intel | `piap-macOS-intel.zip` |
| Linux x86_64 | `piap.AppImage`, `piap_amd64.deb` (Debian/Ubuntu), `piap.x86_64.rpm` (Fedora/RHEL/openSUSE) |

File names stay the same in every version. `SHA256SUMS` lists the SHA-256 fingerprint of each file and `latest.json`
describes the newest version (also kept on the `main` branch of this repository).

## Español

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

## English

piap is the desktop app of the piap network: you send requests to the network and see the answers. If you turn it on,
it also serves other people's requests with your computer's capacity (off by default).

- **Permissions:** internet to talk to the network; the system keychain to store your keys (piap does not send them to
  its servers); its own folder for its settings. It does not need administrator rights to run, does not start on its
  own and does not modify other programs. Two open source components used by the network node ship with it: `peer`
  (Hyperledger Fabric) and `cloudflared` (Cloudflare).
- **System warnings:** while a version says "unsigned" in its notes, Windows may show SmartScreen ("More info", "Run
  anyway") and macOS may say it cannot check the developer (right-click piap, "Open"). The warning is about the missing
  signature, not about anything harmful being found. Signed versions carry the PRAGMATICO SpA signature (Authenticode
  on Windows; Developer ID and notarization on macOS).
- **Check the file:** compute its fingerprint and compare it with `SHA256SUMS` of the same version.

## Português

O piap é o app de desktop da rede piap: você envia pedidos para a rede e vê as respostas. Se ativar, ele também atende
pedidos de outras pessoas com a capacidade do seu computador (vem desligado).

- **Permissões:** internet para falar com a rede; o chaveiro do sistema para guardar suas chaves (o piap não as envia
  para os servidores dele); uma pasta própria para as configurações. Não precisa de permissões de administrador para
  funcionar, não inicia sozinho e não modifica outros programas. Junto ao programa vão dois componentes de código
  aberto usados pelo nó da rede: `peer` (Hyperledger Fabric) e `cloudflared` (Cloudflare).
- **Avisos do sistema:** enquanto uma versão disser "sem assinatura" nas notas, o Windows pode mostrar o SmartScreen
  ("Mais informações", "Executar assim mesmo") e o macOS pode dizer que não consegue verificar o desenvolvedor (botão
  direito no piap, "Abrir"). O aviso se deve à falta de assinatura, não a algo nocivo encontrado. As versões assinadas
  levam a assinatura da PRAGMATICO SpA (Authenticode no Windows; Developer ID e notarização no macOS).
- **Conferir o arquivo:** calcule a impressão digital e compare com o `SHA256SUMS` da mesma versão.

## Verify / Verificar

```sh
# Windows (PowerShell or cmd)
certutil -hashfile piap-Windows-x64.zip SHA256
# macOS
shasum -a 256 piap-macOS-arm64.zip
# Linux
sha256sum --ignore-missing -c SHA256SUMS
```
