[Español](README.es.md) | [English](README.md) | [Português](README.pt.md)

# piap desktop

Versões do app de desktop **piap**, publicadas pela PRAGMATICO SpA. Este repositório só contém as notas de cada versão
e seus arquivos: o código-fonte não está aqui. Site: https://piap.io - Suporte: support@piap.io

| Sistema | Arquivo |
| --- | --- |
| Windows 10/11 (Intel/AMD) | `piap-Windows-x64.zip` |
| Windows 11 em ARM | `piap-Windows-arm64.zip` |
| macOS, chip Apple (M1 ou posterior) | `piap-macOS-arm64.zip` |
| macOS, Intel | `piap-macOS-intel.zip` |
| Linux x86_64 | `piap.AppImage`, `piap_amd64.deb` (Debian/Ubuntu), `piap.x86_64.rpm` (Fedora/RHEL/openSUSE) |

Os nomes dos arquivos são os mesmos em todas as versões. `SHA256SUMS` lista a impressão digital SHA-256 de cada arquivo e
`latest.json` descreve a versão mais recente (também mantida na branch `main` deste repositório).

## Sobre o piap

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

## Verificar

```sh
# Windows (PowerShell or cmd)
certutil -hashfile piap-Windows-x64.zip SHA256
# macOS
shasum -a 256 piap-macOS-arm64.zip
# Linux
sha256sum --ignore-missing -c SHA256SUMS
```
