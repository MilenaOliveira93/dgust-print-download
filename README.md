# Dgust Print — Windows

Distribuição pública do instalador do Dgust Print para Windows x64.

## Download

O instalador oficial será publicado em **Releases** como `Dgust-Print-Setup-0.1.0.exe`.

## Publicação

O workflow `.github/workflows/publish-installer.yml` copia o artefato gerado no repositório privado `MilenaOliveira93/dgust-restaurant` e publica o instalador neste repositório público. O código-fonte do sistema principal permanece privado.

### Configuração necessária (uma vez)

Nas configurações deste repositório, crie o secret **PRIVATE_REPO_TOKEN** com um fine-grained personal access token que tenha acesso somente ao repositório privado `dgust-restaurant`, com permissão **Actions: Read-only** e **Contents: Read-only**. Esse token é usado somente para localizar e baixar o artefato de compilação.

Depois, execute o workflow **Publish Dgust Print installer** na aba Actions. O workflow está inicialmente apontado para a compilação validada #46353017057.

Não publique tokens ou credenciais neste repositório.

Última verificação de publicação: 2026-11-30.
