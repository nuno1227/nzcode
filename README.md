<div align="center">

<img src="images/hero.png" alt="Snoopy Code: editor, terminal e uma equipe de IA no mesmo espaço" width="100%">

<br>

[**Baixar para Windows x64**](https://github.com/nuno1227/snoopy-code/releases/latest/download/Snoopy-Code-Setup-x64.exe) &nbsp;·&nbsp; [Versão e SHA-256](https://github.com/nuno1227/snoopy-code/releases/latest) &nbsp;·&nbsp; [Agents Hotel](https://github.com/nuno1227/agents-hotel)

<sub>Versão 1.1.0 · Windows 10 e 11, x64 · Instalador sem assinatura digital: confira o SHA-256 antes de executar</sub>

</div>

<br>

## Por que Snoopy Code

<table>
<tr>
<td width="33%" valign="top">

### Tudo em uma janela
Editor, terminal e conversa com a IA lado a lado. Você lê o código, pede a mudança e executa o projeto sem trocar de aplicativo.

</td>
<td width="33%" valign="top">

### Uma equipe, não um chat
No **Agents Hotel** integrado, especialistas analisam, implementam e revisam em paralelo, até 8 por projeto, cada um no seu andar.

</td>
<td width="33%" valign="top">

### Entrega que dá para conferir
Cada pedido termina com os arquivos alterados, os testes executados e o que ainda precisa de você. Nada fica escondido.

</td>
</tr>
</table>

## Comece em quatro passos

| | |
| :-- | :-- |
| **1 · Abra um projeto** | Clique em **Abrir projeto** e escolha uma pasta. Em **Configurações → Provedores**, conecte o serviço de IA que você quer usar. |
| **2 · Converse sobre o código** | Abra **Nova sessão**. Confira os arquivos no editor e use o terminal para executar o projeto. |
| **3 · Chame a equipe** | Abra **Agents Hotel**. Confira a pasta, o modelo e o modo de edição antes de enviar o pedido. |
| **4 · Volte quando quiser** | **Continuar** na tela inicial retoma a última sessão. **Buscar sessões** encontra qualquer conversa. |

> **Experimente:** “Confira por que o checkout perde o foco quando o CEP é inválido. Corrija o problema, rode os testes e diga o que ainda precisa ser verificado no navegador.”

## Acompanhe a entrega

No Hotel, os andares mostram quem está trabalhando. Clique no estado do pedido para abrir **Tarefas** e conferir os arquivos alterados, os testes executados e os pontos em aberto. Quando falta uma verificação, **Preparar continuação** monta um novo pedido para você revisar antes de enviar. Seu rascunho é preservado.

![Agents Hotel integrado com uma verificação de teclado pendente e o botão Preparar continuação](images/snoopy-code.png)

## Novidades da 1.1.0

- **Tela inicial nova.** A última sessão, a busca e os projetos ficam juntos. A navegação do Hotel se adapta à largura disponível e respeita a preferência por menos movimento.
- **Entrega mais clara.** O resumo separa o que foi feito do que ainda precisa ser testado. O Hotel identifica o gerenciador de pacotes e pede confirmação se um script de verificação mudar.
- **Mais rápido.** A abertura do aplicativo, o preparo do motor e operações pesadas, como comparar arquivos e criar cópias para os agentes, passaram para Rust. A interface continua em Electron com o motor do OpenCode.

<details>
<summary><strong>Equipe, acessos e memória</strong></summary>
<br>

**Trabalho em paralelo.** Em **Ajustes da execução → Limite por projeto**, escolha de 1 a 8 agentes. O padrão é 4. A equipe automática pode separar tarefas independentes em cópias temporárias e revisar cada parte antes de integrar. Alterações em conflito bloqueiam a integração. O consumo de tokens e o tempo variam conforme o pedido e o provedor.

**Arquivos e terminal.** Use **Só analisar** para conhecer um projeto. Em **Editar original**, os agentes podem modificar arquivos e executar comandos. Scripts do projeto também podem afetar arquivos e serviços externos. Revise os acessos e o destino de cada publicação antes de autorizar.

**Memória e atalhos.** Use o **Cérebro** para consultar as notas do projeto. Para usar o Obsidian, escolha a pasta do Vault e o nível de acesso em **Ajustes**. Trechos consultados podem ser enviados ao modelo. Digite `/` na área do pedido para ver as habilidades disponíveis.

![Preferências do editor no tema claro, com as opções de organização das sessões](images/snoopy-code-claro.png)

</details>

## Instalação e atualizações

1. [Baixe o instalador para Windows x64](https://github.com/nuno1227/snoopy-code/releases/latest/download/Snoopy-Code-Setup-x64.exe) e confira o SHA-256 na [página da versão](https://github.com/nuno1227/snoopy-code/releases/latest). O instalador ainda não tem assinatura digital.
2. Salve o trabalho e espere as tarefas em andamento terminarem antes de instalar.
3. A partir da 1.0.3, o editor procura atualizações no GitHub. **Lembrar-me mais tarde** adia o aviso daquela versão por 24 horas. Na 1.1.0, **Atualizar** baixa e verifica o instalador antes de pedir para fechar e reiniciar. Você também pode escolher **Continuar trabalhando**. Para sair de uma versão antiga, use diretamente o instalador mais recente.

<details>
<summary>O atalho continua abrindo a versão anterior</summary>
<br>

Feche o editor, abra **Snoopy Code** no menu Iniciar e confira a versão em **Configurações → Sobre**. Depois, fixe o ícone de novo na barra de tarefas.

</details>

---

<sub>As imagens usam projetos de demonstração. Este repositório distribui o aplicativo compilado e a documentação. O código do Snoopy Code não é aberto. O <a href="https://github.com/nuno1227/agents-hotel">Agents Hotel independente</a> tem código aberto e também funciona no Antigravity e no VS Code.</sub>
