<div align="center">

<img src="images/snoopycode.png" alt="" width="84">

# Snoopy Code

Editor, terminal e assistente de IA para Windows x64.

[**Baixar instalador**](https://github.com/nuno1227/snoopy-code/releases/latest/download/Snoopy-Code-Setup-x64.exe) · [Versões e SHA-256](https://github.com/nuno1227/snoopy-code/releases) · [Agents Hotel](https://github.com/nuno1227/agents-hotel)

</div>

![Área de trabalho com busca e retomada de sessão](images/snoopy-code-inicio.png)

## Novidades da 1.0.8

O **Agents Hotel** agora reconhece os dez papéis internos em projetos novos, mesmo sem `opencode.json`. A correção resolve a falha `Agent not found: "torre-analista"` no início da análise. O Hotel respeita os agentes personalizados e os que você desativou.

Se a análise já falhou, atualize o editor, confira a pasta selecionada e refaça a etapa no Hotel. Não é necessário criar arquivos de configuração.

## Autonomia e memória

- **Terminal no Agents Hotel.** Em **Editar original**, o agente de desenvolvimento pode escolher ferramentas, executar comandos e conferir o resultado. Use esse modo em projetos de confiança. O terminal pode afetar arquivos e serviços fora do projeto.
- **Decisões durante a tarefa.** O painel da equipe permite autorizar ou recusar ações. O Hotel identifica alguns comandos de maior impacto, mas não detecta todos os efeitos possíveis. Confira o destino antes de aprovar.
- **Login e publicação.** Quando o agente solicita login assistido na Vercel ou Cloudflare, confirme a conta no navegador. O Hotel retoma a tarefa após o login. O fluxo assistido usa Node.js e npx. Confira o endereço publicado e o conteúdo antes de considerar a entrega concluída.
- **Vault por projeto.** No Hotel, abra **Ajustes**, informe a pasta do Obsidian, clique em **Salvar caminho** e escolha o nível de acesso. A mudança vale para as próximas rodadas. Trechos das notas consultadas podem ser enviados ao modelo.

## Do pedido à revisão

1. Abra uma pasta e conecte seu provedor de IA. A tela inicial permite retomar uma conversa ou começar outra.
2. Peça uma mudança, acompanhe os comandos no terminal e confira os arquivos alterados no editor.
3. Para dividir o trabalho entre agentes, abra o **Agents Hotel** integrado. Em **Tarefas**, acompanhe cada etapa e revise a entrega.

![Nova sessão no tema escuro](images/snoopy-code.png)

Personalize o tema, a aparência e a presença no Discord nas configurações. Você decide se o nome do projeto aparece no seu perfil.

![Hotel integrado no tema claro](images/snoopy-code-claro.png)

## Instalação e atualizações

1. [Baixe o instalador para Windows x64](https://github.com/nuno1227/snoopy-code/releases/latest/download/Snoopy-Code-Setup-x64.exe). Se você usa o NZ Code ou o Snoopy Code 1.0.2, faça esta atualização manualmente. Salve o trabalho, aguarde as tarefas terminarem e feche o editor antes de instalar. O perfil é mantido.
2. A partir da **1.0.3**, o Snoopy Code consulta o GitHub 30 segundos depois de abrir e a cada 6 horas. Quando há uma versão nova, um aviso aparece no canto da tela.
3. **Lembrar-me mais tarde** adia o aviso por 24 horas, inclusive se você reabrir o editor. Uma versão mais recente pode aparecer antes.
4. **Atualizar** baixa o instalador e confere o SHA-256. A partir da 1.0.7, depois da sua confirmação, o editor fecha, instala a atualização em segundo plano e reabre. Versões anteriores ainda podem abrir o instalador. Se estiver no meio de uma tarefa, escolha **Continuar trabalhando**.

**O aviso voltou depois de instalar?** Feche todas as janelas e abra o Snoopy Code pelo menu Iniciar. Confira a versão em **Configurações → Sobre**. Se a barra de tarefas abrir uma cópia antiga, desafixe o ícone e fixe a versão do menu Iniciar.

O instalador não tem assinatura digital. Para downloads manuais, compare o SHA-256 com o da [versão atual](https://github.com/nuno1227/snoopy-code/releases/latest).

Este repositório distribui o aplicativo compilado e a documentação. O [Agents Hotel independente](https://github.com/nuno1227/agents-hotel) tem código aberto e também funciona em outras IDEs.
