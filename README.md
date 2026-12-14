<div align="center">

# NZ Code

**Editor para Windows com o Agents Hotel integrado.**

[Baixar instalador · Windows x64](https://github.com/nuno1227/nzcode/releases/latest/download/NZ-Code-Setup-x64.exe) · [Versões e verificação](https://github.com/nuno1227/nzcode/releases) · [Código do Agents Hotel](https://github.com/nuno1227/agents-hotel)

</div>

## Primeiros passos

1. Feche instalações anteriores do NZ Code e execute **NZ-Code-Setup-x64.exe**. A instalação é feita no perfil do usuário.
2. Abra **NZ Code Desktop** pelo menu Iniciar e configure seu provedor e modelo.
3. Abra uma pasta de projeto e selecione **Agents Hotel** na barra lateral. A integração já vem instalada.
4. Para conhecer o projeto sem solicitar edições, escolha **Só analisar** antes de enviar o pedido. Em **Editar original**, os agentes podem alterar arquivos e executar comandos.

## O que está incluído

No Hotel, você pode delegar um pedido, acompanhar as etapas no elevador e consultar as respostas em **Tarefas**. Os andares têm personagens e salas com layouts editáveis. A paleta acompanha as preferências do NZ Code.

O conteúdo necessário para a tarefa pode ser enviado ao provedor selecionado. Confira as alterações antes de aplicá-las e mantenha uma cópia do projeto.

## Distribuição

Este repositório distribui o instalador do NZ Code. A versão atual é para Windows x64 e não tem assinatura de editor verificada. Compare o SHA-256 do arquivo com o publicado na página da versão.

```powershell
Get-FileHash .\NZ-Code-Setup-x64.exe -Algorithm SHA256
```

Para atualizar, baixe a versão mais recente desta página. Para remover, abra **Configurações → Aplicativos → Aplicativos instalados → NZ Code Desktop**.

O [Agents Hotel](https://github.com/nuno1227/agents-hotel) também é um projeto open source independente. O repositório dele oferece extensão para VS Code e Antigravity IDE e um lançador para outros terminais Windows. Não é necessário instalar o NZ Code para usá-lo.
