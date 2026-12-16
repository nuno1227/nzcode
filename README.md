<div align="center">

<img src="images/snoopycode.png" width="100" alt="Snoopy Code">

# Snoopy Code

**Uma IDE para Windows que reúne editor, terminal e agentes de IA no mesmo projeto.**

[**Baixar para Windows x64**](https://github.com/nuno1227/snoopy-code/releases/latest/download/Snoopy-Code-Setup-x64.exe) · [Histórico de versões](https://github.com/nuno1227/snoopy-code/releases) · [Agents Hotel](https://github.com/nuno1227/agents-hotel)

</div>

![Nova sessão no tema escuro](images/snoopy-code.png)

## Do primeiro pedido à revisão

Abra uma pasta, selecione um modelo e comece com uma pergunta sobre o código. Para uma mudança pequena, use a conversa diretamente. Se a tarefa envolver várias áreas, abra o **Agents Hotel** para acompanhar o trabalho da equipe.

| Recurso | Como usar |
| --- | --- |
| Projetos e sessões | Alterne entre projetos e encontre conversas anteriores pela busca. |
| Modelos e provedores | Conecte uma conta em Provedores e escolha um modelo disponível para a sessão. A disponibilidade e os custos dependem do provedor. |
| Editor e terminal | Confira os arquivos alterados e execute os comandos de teste do projeto. |
| Revisão | Compare as mudanças no diff e peça ao agente que investigue uma falha específica. |
| Agents Hotel | Distribua tarefas entre especialistas, acompanhe cada etapa e participe das decisões pendentes. |
| Aparência | Escolha um tema claro ou escuro e ajuste a leitura nas preferências. |

## Experimente no seu projeto

1. Clique em **Adicionar projeto** e escolha a pasta de trabalho.
2. Abra **Nova sessão** e escolha o modelo.
3. Peça uma análise antes de autorizar mudanças. Um exemplo de pedido segue abaixo.

> Identifique onde o formulário valida o e-mail. Mostre os arquivos envolvidos e proponha um teste para o caso de um endereço inválido.

![Nova sessão no tema claro](images/snoopy-code-claro.png)

<details>
<summary>Ver a tela inicial e a busca de sessões</summary>

![Início do Snoopy Code](images/snoopy-code-inicio.png)

</details>

## Discord e privacidade

Com o Discord Desktop aberto, a presença pode exibir mensagens como **Explorando Portfólio** ou **Desenvolvendo em Portfólio**. A presença, o tempo de uso e o nome do projeto vêm ativados por padrão. Se o nome do projeto for confidencial, desative essa opção antes de abrir a pasta.

Em **Configurações → Preferências → Discord**, você pode ocultar o projeto, desligar o cronômetro, exibir o Agents Hotel ou desativar a integração inteira.

## Instalação e atualização

Feche o NZ Code ou o Snoopy Code antes de executar [Snoopy-Code-Setup-x64.exe](https://github.com/nuno1227/snoopy-code/releases/latest/download/Snoopy-Code-Setup-x64.exe). A nova marca mantém o perfil da instalação anterior. Abra **Snoopy Code** pelo menu Iniciar. Se um ícone antigo continuar fixado na barra de tarefas, desafixe-o e fixe a nova entrada do menu Iniciar.

O instalador não tem assinatura digital. Para conferir o download, execute este comando no PowerShell na pasta do arquivo e compare o resultado com o SHA-256 da versão publicada.

```powershell
Get-FileHash .\Snoopy-Code-Setup-x64.exe -Algorithm SHA256
```

Este repositório distribui o aplicativo compilado e a documentação. O [Agents Hotel independente](https://github.com/nuno1227/agents-hotel) tem código aberto em seu próprio repositório.
