# Curadoria — instalador

Ferramenta para Windows que apoia o trabalho de curadoria de feedbacks da SOFIA.

Funciona apenas para quem já tem acesso autorizado aos sistemas utilizados (a rede e a VPN da Prefeitura e as próprias contas). Este repositório **não é um canal oficial da Prefeitura** e contém somente o instalador.

## Baixar

Abra a página [Releases](../../releases/latest) e baixe o arquivo `Curadoria-Setup-<versão>.exe`.

## Instalar

1. Execute o instalador. Não é preciso ser administrador.
2. O instalador **não tem assinatura digital**: o Windows pode mostrar o aviso do SmartScreen. Antes de continuar, confira o código SHA-256 informado na página da versão:

   ```powershell
   Get-FileHash .\Curadoria-Setup-1.4.0.exe -Algorithm SHA256
   ```

3. É necessário o Google Chrome ou o Microsoft Edge. O restante já vai no programa.

## Atualizar

Feche o Curadoria e execute o instalador da versão nova por cima. Os dados ficam em `%APPDATA%\Curadoria` e são mantidos. Antes de atualizar, vale fazer uma cópia dessa pasta: uma versão nova pode mudar o formato do banco, que deixa de servir para versões anteriores.

As credenciais são cadastradas em cada computador e ficam guardadas, criptografadas, apenas nele.
