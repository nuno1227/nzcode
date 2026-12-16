<div align="center">

# NZ Code

**Uma IDE para Windows que reúne código, terminal e agentes de IA no mesmo projeto.**

[![Baixar NZ Code para Windows x64](https://img.shields.io/badge/Baixar_NZ_Code-Windows_x64-9A5324?style=for-the-badge)](https://github.com/nuno1227/nzcode/releases/latest/download/NZ-Code-Setup-x64.exe)

[Primeiro projeto](#primeiro-projeto) · [Recursos](#recursos) · [Agents Hotel](#agents-hotel) · [Instalação](#instalação-e-atualizações) · [Versões](https://github.com/nuno1227/nzcode/releases)

</div>

O NZ Code é um ambiente de desenvolvimento baseado no [OpenCode](https://github.com/anomalyco/opencode). Abra uma pasta, escolha um modelo de IA e trabalhe com os arquivos do projeto. Você pode investigar um erro em uma conversa, testar uma correção no terminal e conferir cada linha alterada no painel de revisão.

Para uma tarefa pontual, comece em **Nova sessão**. Para dividir o trabalho entre análise, desenvolvimento e revisão, abra o **Agents Hotel**.

[![Nova sessão no NZ Code com atalhos para analisar, revisar e planejar](https://desgramapelada.cv/nz-sessao.png)](https://desgramapelada.cv/nz-sessao.png)

## Aparência e navegação

Na abertura, o monograma NZ e as curvas acompanham a paleta da IDE. Você pode desativar as animações em **Aparência** ou usar a preferência de movimento reduzido do sistema.

[![Abertura do NZ Code no tema Ink](https://desgramapelada.cv/nz-abertura.png)](https://desgramapelada.cv/nz-abertura.png)

Na [tela inicial](https://desgramapelada.cv/nz-inicio.png), escolha **Nova sessão** para trabalhar com um assistente ou **Agents Hotel** para acompanhar uma equipe. No tema **Ink**, os botões e os atalhos usam o mesmo tom de âmbar que ilumina o letreiro do Hotel.

Em [**Aparência**](https://raw.githubusercontent.com/nuno1227/agents-hotel/main/docs/temas-nz.png), experimente **Cloud** para trabalhar com mais luz. A troca também muda o cenário do Hotel.

## Primeiro projeto

1. [Instale o NZ Code](#instalação-e-atualizações) e abra **NZ Code Desktop** pelo menu Iniciar.
2. Em **Configurações → Provedores**, conecte o serviço de IA que pretende usar. Em **Modelos**, confira as opções disponíveis para a sua conta.
3. Use **Abrir projeto** para escolher a pasta do código. Abra uma **Nova sessão** e selecione o modelo.
4. Comece com um pedido que tenha um resultado fácil de conferir.

> Leia o README e os arquivos de configuração. Explique como iniciar o projeto, qual arquivo abre a primeira tela e qual comando roda os testes. Por enquanto, não altere nada.

Com esse contexto, você pode selecionar um trecho de código, adicioná-lo à conversa e pedir uma mudança específica.

> Ao enviar o formulário vazio, nada acontece. Mostre uma mensagem abaixo do campo obrigatório, mantenha os dados já digitados e teste o envio com e sem esse campo.

Abra **Revisão** para conferir os arquivos modificados. No **Terminal**, execute o comando de teste que corresponde ao projeto. Se houver uma falha, selecione a saída relevante e continue na mesma sessão.

## Recursos

| Área | O que dá para fazer |
| --- | --- |
| **Projetos e arquivos** | Alternar entre pastas, abrir arquivos e enviar linhas selecionadas como contexto de um pedido. |
| **Sessões** | Buscar conversas anteriores, retomar uma investigação ou bifurcar uma conversa a partir de uma mensagem para testar outra solução. |
| **Modelos e agentes** | Escolher o provedor, trocar de modelo e ajustar o nível de raciocínio quando o modelo oferecer essa opção. |
| **Terminal integrado** | Rodar o projeto, instalar dependências e executar testes na pasta em que você está trabalhando. |
| **Revisão de alterações** | Comparar o conteúdo anterior e o novo, identificar quais arquivos mudaram e decidir o que manter antes do commit. |
| **Espaços de trabalho** | Usar uma árvore de trabalho do Git (*worktree*) para experimentar outra solução em uma pasta separada. |
| **Contexto** | Acompanhar o limite do modelo e compactar uma conversa longa em um resumo para continuar o trabalho. |
| **Ambientes** | Trabalhar no Windows ou usar as integrações com WSL e SSH quando esses ambientes estiverem configurados. |
| **Personalização** | Ajustar atalhos e notificações. Em **Aparência**, escolher temas claros ou escuros, animações e efeitos do cursor. |

### Quando abrir outra sessão?

- **Continue na mesma** se estiver corrigindo um teste que falhou durante a tarefa atual.
- **Bifurque a conversa** para comparar duas abordagens a partir do mesmo ponto. As conversas ficam separadas, mas ainda podem editar os mesmos arquivos.
- **Use uma worktree** quando duas tarefas precisarem alterar o mesmo código em paralelo. Assim, cada uma trabalha em sua própria pasta.

## Agents Hotel

O Hotel é a área do NZ Code para coordenar uma equipe de agentes. Já vem instalado e usa os provedores conectados à IDE. Abra **Agents Hotel** na barra lateral ou pressione **Ctrl + Shift + G**.

### Agents Hotel 1.7.0

Em **Workspace**, leia a conversa ao lado dos arquivos e compare as capturas de uma edição. O **Estúdio** salva a paleta e as referências no **Cérebro** do projeto.

![Workspace do Agents Hotel com uma entrega de demonstração](https://raw.githubusercontent.com/nuno1227/agents-hotel/v1.7.0/docs/hotel-170-workspace.png)

Use **Maestro** para orientar a próxima etapa ou pausar a equipe. Em **Ajustes**, defina limites para a rodada e ative verificações em navegador para projetos locais de teste. A inspeção requer Python, Playwright, Chrome ou Edge e um modelo com visão. [Veja o passo a passo e os limites dos testes](https://github.com/nuno1227/agents-hotel/tree/v1.7.0#agents-hotel-170).

Para que a revisão consiga confirmar o resultado, guarde os fatos que toda a equipe precisa conferir numa nota de projeto. Por exemplo, registre o nome oficial de uma loja no **Cérebro** e reserve para a habilidade de Desenvolvimento a forma de montar o título da página.

### Gestão de equipes

Abra **Cidade** para alternar entre projetos em execução. O mapa mostra as filas e as decisões pendentes. Ao trocar de projeto, confira a pasta e escolha novamente o modo de edição.

Abra **Diretor** para favoritar hotéis, conferir entregas, pausar uma fila, ordenar pedidos e definir dependências. A aba **Consumo** reúne chamadas e tokens informados. Os limites diários regulam novos pedidos e podem ser ultrapassados por rodadas já em andamento. A aba **Memória** guarda preferências do projeto.

Em **Entregas → Arquivos**, compare versões e restaure textos elegíveis do hotel atual. Confira a prévia antes de confirmar. Cópias locais podem conter informações privadas. A captura parcial não substitui backups. [Veja os limites e a galeria do Hotel](https://github.com/nuno1227/agents-hotel#modo-diretor--150).

![Painel Diretor com projetos de demonstração no Agents Hotel 1.5.0](https://raw.githubusercontent.com/nuno1227/agents-hotel/v1.5.0/docs/hotel-150-diretor.png)

*Diretor com dados de demonstração da edição independente. No NZ Code, os modelos vêm da própria IDE.*

### Acompanhe a equipe no prédio

[![Agents Hotel com a saída da execução abaixo do prédio e o elevador à direita](https://desgramapelada.cv/nz-hotel-log.png)](https://desgramapelada.cv/nz-hotel-log.png)

*Tarefa de demonstração no NZ Code. [Veja o prédio com o log fechado](https://desgramapelada.cv/nz-hotel-predio.png).*

Clique em **Log** para ler a saída abaixo do prédio. A saída tem rolagem própria e quebra linhas longas. Pressione **Esc** para fechar o painel sem sair do Hotel. Use a roda do mouse para ampliar o cenário, arraste para ver outros andares ou dê dois cliques para voltar a 100%.

O painel à direita mantém o pedido à vista. O contador avança quando uma etapa é entregue. Clique no nome da etapa para conferir o trabalho ou em **Elevador** para recolher o painel. Em janelas estreitas, ele começa fechado.

| Aba | Para que serve |
| --- | --- |
| **Prédio** | Envie pedidos, visite os andares, personalize as salas e acompanhe o repasse de trabalho pelo elevador. |
| **Equipes** | Escolha os especialistas e defina quais etapas dependem das anteriores. |
| **Tarefas** | Leia o resultado de cada etapa e veja onde a equipe encontrou um problema. |
| **Atividade** | Consulte os acontecimentos da execução em ordem. |

Em **Hotel e IA**, você pode escolher modelos por dificuldade ou definir um modelo para um especialista. Confira o modo de execução antes de enviar o pedido.

- **Só analisar** é indicado para diagnóstico e planejamento.
- **Propor em uma cópia** permite revisar a proposta separadamente antes de aplicá-la.
- **Editar original** permite alterações diretas na pasta selecionada.

Quer usar o Hotel em outro editor? O [projeto open source](https://github.com/nuno1227/agents-hotel) oferece uma extensão para VS Code e Antigravity IDE e um lançador para terminais Windows. No Antigravity IDE, o Hotel usa os modelos da conta do Antigravity CLI. No VS Code e no terminal comum, usa o OpenCode local.

## Instalação e atualizações

**Windows x64** · [Baixar instalador](https://github.com/nuno1227/nzcode/releases/latest/download/NZ-Code-Setup-x64.exe) · [Ver todas as versões](https://github.com/nuno1227/nzcode/releases)

O instalador inclui o aplicativo e o serviço local. Você não precisa instalar o OpenCode separadamente. Para usar worktrees, tenha o Git disponível e abra um repositório Git.

1. Baixe **NZ-Code-Setup-x64.exe**. Os arquivos automáticos *Source code* do GitHub contêm apenas a documentação deste repositório.
2. O instalador atual não tem assinatura digital de editor. Para conferir se o arquivo corresponde à versão publicada, abra o PowerShell na pasta do download e compare o resultado com o SHA-256 da [mesma versão](https://github.com/nuno1227/nzcode/releases/latest).

   ```powershell
   Get-FileHash .\NZ-Code-Setup-x64.exe -Algorithm SHA256
   ```

3. Feche o NZ Code, execute o instalador e abra **NZ Code Desktop**. A instalação é feita no perfil do usuário.

Para atualizar, feche o aplicativo e instale a versão mais recente deste repositório. Para remover, abra **Configurações do Windows → Aplicativos → Aplicativos instalados → NZ Code Desktop**.

## Dúvidas frequentes

<details>
<summary><strong>Preciso pagar para usar os modelos?</strong></summary>

Cada provedor define preços, cotas e disponibilidade. Confira as condições da sua conta antes de iniciar uma execução com vários agentes. Uma única tarefa pode gerar várias chamadas de IA.

</details>

<details>
<summary><strong>Meus arquivos ficam no computador?</strong></summary>

Em projetos locais, o NZ Code trabalha na pasta que você abriu. Quando você usa um modelo remoto, o provedor pode receber seu pedido, trechos de arquivos e saídas de ferramentas. Evite incluir senhas, chaves e dados privados. Revise os pedidos de permissão antes de liberar comandos e alterações.

</details>

<details>
<summary><strong>Conectei uma conta, mas o modelo não aparece. O que conferir?</strong></summary>

Confira se a conta está conectada em **Provedores**, se ela tem acesso ao modelo e se o modelo está habilitado em **Modelos**. No Hotel, confira também o filtro de provedor em **Hotel e IA**.

</details>

<details>
<summary><strong>Onde relato um problema?</strong></summary>

[Abra uma issue](https://github.com/nuno1227/nzcode/issues/new) com a versão do NZ Code, a versão do Windows, os passos para reproduzir o problema e o que você esperava ver. Remova informações privadas das capturas e dos logs antes de enviar.

</details>

---

Este repositório distribui o **NZ Code** para Windows e sua documentação. O código do **Agents Hotel** está disponível [em repositório próprio, sob a licença MIT](https://github.com/nuno1227/agents-hotel).
