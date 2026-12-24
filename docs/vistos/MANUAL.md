# Manual do Vistos Studio

Para quem analisa processos e quer usar o ChatGPT, o Claude e o Gemini juntos. Versão 0.1.25 para Windows e 0.1.24 para Mac. Dezembro de 2026.

As telas mostram processos fictícios e respostas de demonstração.

## Índice

- [1. O que é o Vistos Studio](#1-o-que-é-o-vistos-studio)
- [2. Antes de começar](#2-antes-de-começar)
- [3. Seu primeiro processo](#3-seu-primeiro-processo)
- [4. Conhecendo a tela](#4-conhecendo-a-tela)
- [5. Fazendo perguntas](#5-fazendo-perguntas)
- [6. Conferindo as fontes](#6-conferindo-as-fontes)
- [7. Comparativa: a mesma tarefa às três IAs](#7-comparativa-a-mesma-tarefa-às-três-ias)
- [8. Segunda opinião](#8-segunda-opinião)
- [9. Colaborativa: uma chefe e a equipe](#9-colaborativa-uma-chefe-e-a-equipe)
- [10. Trocar a IA, o modelo e o raciocínio](#10-trocar-a-ia-o-modelo-e-o-raciocínio)
- [11. Criando seus pedidos prontos](#11-criando-seus-pedidos-prontos)
- [12. Análise em massa](#12-análise-em-massa)
- [13. Grupos e organização](#13-grupos-e-organização)
- [14. Minuta: do rascunho ao Word](#14-minuta-do-rascunho-ao-word)
- [15. Integrações: ligar o PJe e outros sistemas](#15-integrações-ligar-o-pje-e-outros-sistemas)
- [16. Autorizações](#16-autorizações)
- [17. Sigilo e dados pessoais](#17-sigilo-e-dados-pessoais)
- [18. Um processo do começo ao fim](#18-um-processo-do-começo-ao-fim)
- [19. Problemas comuns](#19-problemas-comuns)
- [20. Palavras da tela](#20-palavras-da-tela)

## 1. O que é o Vistos Studio

_Você entrega o processo. O ChatGPT, o Claude e o Gemini leem os documentos e trabalham para você._

Pense em três servidores muito rápidos na sua mesa: o **ChatGPT**, o **Claude** e o **Gemini**.

Você pode pedir o serviço a um só. Pode pedir a mesma coisa aos três e comparar. Ou pode falar com um deles, que divide o trabalho com os outros.

Quem decide é você. As IAs leem, resumem e rascunham. Você confere e assina.

### As três formas de trabalhar

| Modo             | Como funciona                                                                                   | Quando usar                                              |
| ---------------- | ----------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **Individual**   | Uma IA responde. É como pedir a um servidor.                                                    | No dia a dia: resumo, cronologia, minuta.                |
| **Comparativa**  | Até três IAs fazem a mesma tarefa, sem ver a resposta das outras. É como um colegiado.          | Quando a dúvida é difícil e você quer mais de uma visão. |
| **Colaborativa** | Uma IA é a chefe. Ela divide o serviço, recebe as partes e junta tudo. É como uma força-tarefa. | Quando o serviço é grande e tem partes diferentes.       |

### O que mais ele faz

- Mostra **de onde saiu cada informação**: documento e página, com o trecho em amarelo.
- Faz **o mesmo pedido para vários documentos ou processos** de uma vez.
- Abre a minuta em um **editor**, com o timbre da sua unidade, e baixa em **Word**.
- Guarda os **seus pedidos prontos**, para você não digitar de novo.
- Consulta sistemas de fora, como o PJe, por meio de **integrações**.

### Sobre este manual

Os números laranja nas telas mostram onde clicar. O texto em **negrito** é o nome do botão ou o que você digita.

> [!WARNING]
> **Atenção.** O processo, as pessoas e os documentos das telas são inventados. As respostas também são de demonstração. As das suas IAs serão diferentes.

## 2. Antes de começar

_Você precisa do aplicativo instalado e de pelo menos uma IA conectada._

### Do que você precisa

| IA          | Programa que faz a conexão | Com que conta você entra |
| ----------- | -------------------------- | ------------------------ |
| **ChatGPT** | Codex                      | Sua conta do ChatGPT     |
| **Claude**  | Claude Code                | Sua conta do Claude      |
| **Gemini**  | Google Antigravity         | Sua conta Google         |

- **Uma IA já basta** para começar. Com duas ou três, você usa a Comparativa e a Colaborativa.
- Você usa a **sua assinatura**. Não precisa de chave de API.
- Cada empresa decide quais planos dão acesso e qual é o limite de uso. Confira no site dela.

> [!None]
> **Para que servem esses programas.** O Codex, o Claude Code e o Antigravity são como a chave da sala de cada servidor. Você instala uma vez, entra com a sua conta e não mexe mais.

### Passo 1. Instalar o aplicativo

**No Windows:**

1. Abra o arquivo **Vistos-Studio-0.1.25-x64.exe**.
2. O Windows pode avisar que não conhece o programa. Isso acontece porque o instalador ainda não tem assinatura digital. Se você recebeu o arquivo de quem confia, clique em **Mais informações** e em **Executar assim mesmo**.
3. Espere terminar e abra o **Vistos Studio**.

> [!TIP]
> **Dica.** Já tem uma versão antiga? Feche o aplicativo e instale a nova por cima. Não precisa desinstalar.

**No Mac**, há dois arquivos. Descubra qual é o seu:

1. Clique no **menu Apple**, no alto da tela, e em **Sobre Este Mac**.
2. Apareceu **Chip**? Use o arquivo **Vistos-Studio-0.1.24-arm64.dmg**.
3. Apareceu **Processador**? Use o arquivo **Vistos-Studio-0.1.24-x64.dmg**.

Agora instale:

1. Abra o arquivo e arraste o **Vistos Studio** para **Aplicativos**.
2. Abra o Vistos Studio pela pasta Aplicativos. O Mac vai bloquear na primeira vez, porque o instalador ainda não tem a assinatura da Apple.
3. Vá em **Ajustes do Sistema**, **Privacidade e Segurança**. Desça até **Segurança** e clique em **Abrir Mesmo Assim**.
4. Digite a senha do seu Mac e confirme. Isso é só na primeira vez.

> [!WARNING]
> **Atenção.** Só faça isso se você recebeu o arquivo de quem confia. O botão **Abrir Mesmo Assim** some depois de cerca de uma hora: se não o encontrar, tente abrir o aplicativo de novo. Um Mac do trabalho pode não permitir.

### Passo 2. Conectar as IAs

A primeira tela mostra as três IAs e a situação de cada uma.

<img src="imagens/manual/01-boas-vindas.webp" alt="As três IAs conectadas. Clique em Começar (1)." width="760">

<sub>Figura 1. As três IAs conectadas. Clique em <b>Começar</b> (1).</sub>

1. Olhe a IA que você quer usar. Se estiver escrito **Conectado**, está pronta.
2. Se não estiver, clique no botão ao lado dela e siga o que a tela pedir. O aplicativo ajuda a instalar o programa e abre a página de entrada.
3. Entre com a sua conta no navegador e volte ao aplicativo.
4. Repita com as outras IAs, se quiser.
5. Clique em **Começar**.

> [!TIP]
> **Dica.** Para conectar outra IA depois, abra **Configurações** e clique em **Provedores**.

## 3. Seu primeiro processo

_Cada processo ganha uma pasta própria. É o espaço de trabalho dele._

### Criar o espaço do processo

1. Na barra da esquerda, clique em **Adicionar processo**.
2. Escreva o **número do processo** (1). O aplicativo confere o dígito. Pode deixar em branco.
3. Escreva um nome fácil de reconhecer (2). Exemplo: **Cobrança - Ana x Comércio Modelo**.
4. Clique em **Criar espaço de trabalho** (3).

<img src="imagens/manual/02-adicionar-processo.webp" alt="Número (1), identificação (2) e criar (3)." width="580">

<sub>Figura 2. Número (1), identificação (2) e criar (3).</sub>

> [!TIP]
> **Dica.** Os documentos já estão em uma pasta do computador? Clique em **Usar essa pasta**, no fim da janela.

### Colocar os documentos

Copie os PDFs e arquivos do Word para a pasta do processo. A pasta fica em **Documentos**, dentro de **Vistos Studio**.

Se a sua pasta Documentos estiver no OneDrive, o aplicativo cria a pasta fora dele, em **C:\Usuários\seu nome\Vistos Studio**. Assim os autos não vão para a nuvem sem você querer.

> [!TIP]
> **Dica.** Dê nomes claros aos arquivos: **01-peticao-inicial.pdf**, **02-contrato.pdf**. As IAs acham mais rápido, e você também.

### Abrir uma conversa no processo

1. Clique em **Nova conversa**.
2. Se você tiver mais de um processo, escolha qual (1).

<img src="imagens/manual/02b-escolher-processo.webp" alt="Escolha o processo da conversa (1)." width="620">

<sub>Figura 3. Escolha o processo da conversa (1).</sub>

## 4. Conhecendo a tela

_À esquerda ficam os processos e as conversas. No meio, você pede. À direita, abrem os documentos._

<img src="imagens/manual/03-nova-conversa.webp" alt="A tela inteira." width="760">

<sub>Figura 4. A tela inteira.</sub>

De perto, o lugar onde você pede:

<img src="imagens/manual/03-nova-conversa-5.webp" alt="O campo de mensagem e os botões em volta dele." width="760">

<sub>Figura 5. O campo de mensagem e os botões em volta dele.</sub>

| Nº  | O que é               | Para que serve                            |
| --- | --------------------- | ----------------------------------------- |
| 1   | **Campo de mensagem** | Escreva aqui o que você precisa.          |
| 2   | **Modo**              | Individual, Comparativa ou Colaborativa.  |
| 3   | **Modelo**            | Qual IA responde e com quanto raciocínio. |
| 4   | **Permissões**        | Quando a IA precisa da sua autorização.   |
| 5   | **Pedidos prontos**   | Um clique escreve o pedido para você.     |
| 6   | **Enviar**            | Manda o pedido.                           |

### Barra da esquerda

- **Nova conversa**: começa uma análise.
- **Adicionar processo**: cria a pasta de um processo.
- **Análise em massa**: faz o mesmo pedido para vários processos.
- **Pesquisar**: encontra conversas antigas.
- **Biblioteca**: os seus pedidos prontos.
- **Integrações**: a ligação com sistemas de fora, como o PJe.
- **Configurações**: tudo o que se ajusta.

### Onde ficam as conversas

Cada processo é uma **pasta**. As conversas dele ficam dentro. Clique no nome para abrir ou fechar a pasta.

<img src="imagens/manual/04b-barra-lateral.webp" alt="Uma pasta por processo (1). Dentro dela, um grupo (2) junta as conversas da mesma tarefa." width="248">

<sub>Figura 6. Uma pasta por processo (1). Dentro dela, um grupo (2) junta as conversas da mesma tarefa.</sub>

- A Comparativa e a análise em massa viram um **grupo** dentro da pasta. Clique no nome do grupo para abrir ou recolher.
- Passe o mouse na pasta e clique no **+** para começar uma conversa naquele processo.
- **Conversas avulsas** guarda o que não é de nenhum processo.
- As conversas **sobrestadas** e **concluídas** ficam no fim, fora do caminho.

> [!TIP]
> **Dica.** Prefere uma lista só, com tudo misturado? Desligue **Conversas por espaço de trabalho** em **Configurações**, **Aparência**.

### Mudar o idioma das telas

Vá em **Configurações**, **Geral**, **Idioma**. Há **Português (Brasil)** e **English**. As IAs continuam respondendo em português.

### Três sinais para lembrar

No campo de mensagem, três sinais abrem uma lista:

| Digite | Abre                                | Exemplo                                          |
| ------ | ----------------------------------- | ------------------------------------------------ |
| **@**  | Documentos, IAs e outras conversas  | Leia **@02-contrato.pdf** e diga qual é a multa. |
| **/**  | Pedidos prontos                     | **/resumo**                                      |
| **$**  | Habilidades instaladas nas suas IAs | **$contar-prazo**                                |

> [!TIP]
> **Dica.** Você não é obrigado a usar o **@**. Sem ele, a IA procura nos documentos da pasta. Use quando quiser apontar um documento certo.

## 5. Fazendo perguntas

_Escreva como você pediria a um colega. Ou clique em um pedido pronto._

### Do jeito mais rápido: pedido pronto

1. Abra uma **Nova conversa** no processo.
2. Clique em **Resumo**, embaixo do campo.
3. O pedido aparece escrito (1). Mude o que quiser.
4. Clique em enviar (2).

<img src="imagens/manual/05-pedido-resumo.webp" alt="O pedido pronto entra no campo (1). Você confere e envia (2)." width="760">

<sub>Figura 7. O pedido pronto entra no campo (1). Você confere e envia (2).</sub>

Em **Mais** ficam os outros pedidos.

<img src="imagens/manual/04-mais-pedidos.webp" alt="A lista completa de pedidos prontos." width="760">

<sub>Figura 8. A lista completa de pedidos prontos.</sub>

### O que cada pedido faz

| Pedido                  | O que você recebe                                       |
| ----------------------- | ------------------------------------------------------- |
| **Resumo**              | Partes, pedido, andamento, decisões e próximo ato.      |
| **Cronologia**          | Linha do tempo, com a fonte de cada data.               |
| **Triagem**             | Classe, fase, urgência, prioridade e ato seguinte.      |
| **Pendências**          | O que falta cumprir, por quem e desde quando.           |
| **Prescrição**          | Marcos, prazo aplicável e a conta demonstrada.          |
| **Intimações**          | Quem foi intimado, como, quando e com que resultado.    |
| **Audiência**           | Roteiro com pontos controvertidos, provas e perguntas.  |
| **Provas**              | Cada fato e as provas a favor e contra.                 |
| **Conexão**             | Outros processos ligados a este.                        |
| **Minuta**              | Rascunho do ato, com as fontes para conferência.        |
| **Certidão**            | Rascunho de certidão, só com fatos verificáveis.        |
| **Revisar minuta**      | Confere nomes, números, datas, fundamentos e português. |
| **Comparar documentos** | O que muda de um documento para outro.                  |

### Do seu jeito: escrevendo

Um bom pedido diz três coisas: **o que procurar**, **onde** e **como entregar**.

> [!NOTE]
> **Exemplo.** Leia a contestação e o recibo. Diga se a ré provou o pagamento das duas parcelas. Responda em uma tabela com parcela, valor, prova e página.

Depois da resposta, continue na mesma conversa. A IA lembra do que já foi dito.

> [!NOTE]
> **Exemplo.** Agora refaça a tabela só com o que ficou sem prova.

## 6. Conferindo as fontes

_Toda informação importante vem com o documento e a página. Clique e confira._

<img src="imagens/manual/06-resumo-pronto.webp" alt="A resposta e o que você pode fazer com ela." width="760">

<sub>Figura 9. A resposta e o que você pode fazer com ela.</sub>

| Nº  | O que é                                                             |
| --- | ------------------------------------------------------------------- |
| 1   | **Fonte.** Clique para abrir o documento na página certa.           |
| 2   | **Conferir as referências.** O aplicativo confere todas de uma vez. |
| 3   | **Baixar em Word.** Salva a resposta em um arquivo do Word.         |
| 4   | **Editar minuta.** Abre a resposta em um editor.                    |
| 5   | **Segunda opinião.** Pede a outra IA que analise.                   |
| 6   | **Quem respondeu.** O nome da IA que escreveu esta resposta.        |

### Abrir uma fonte

Clique na fonte, por exemplo **Recibo, p. 1**. O documento abre ao lado, com o trecho em amarelo.

<img src="imagens/manual/07-fonte-aberta.webp" alt="O recibo aberto ao lado da resposta, com o trecho localizado." width="760">

<sub>Figura 10. O recibo aberto ao lado da resposta, com o trecho localizado.</sub>

### Conferir todas de uma vez

Clique em **Conferir as referências**. O aplicativo procura cada trecho no documento, sem usar IA.

<img src="imagens/manual/08-conferir-referencias.webp" alt="Neste exemplo, os cinco trechos estão onde a resposta diz." width="760">

<sub>Figura 11. Neste exemplo, os cinco trechos estão onde a resposta diz.</sub>

> [!WARNING]
> **Atenção.** O trecho estar no documento não garante que a conclusão esteja certa. A leitura jurídica continua sendo sua.
>
> Se a página for uma imagem escaneada, o aplicativo avisa que não conseguiu conferir. Abra e leia.

## 7. Comparativa: a mesma tarefa às três IAs

_Como em um colegiado: cada IA dá o seu voto sem ver o das outras._

### Como fazer

1. Abra uma **Nova conversa** no processo.
2. Clique no modo, onde está escrito **Individual**.
3. Escolha **Comparativa** (1).

<img src="imagens/manual/10-modos.webp" alt="Escolha Comparativa na lista de modos (1)." width="760">

<sub>Figura 12. Escolha Comparativa na lista de modos (1).</sub>

4. O aplicativo já marca as IAs conectadas. Para trocar, clique nos nomes delas. São **até três**.

<img src="imagens/manual/11a-comparativa-escolher.webp" alt="O sinal ✓ mostra o que está marcado. Clique para marcar ou desmarcar." width="760">

<sub>Figura 13. O sinal ✓ mostra o que está marcado. Clique para marcar ou desmarcar.</sub>

5. Escreva o pedido (1). Confira se está em **Comparativa** (2) e envie (3).

<img src="imagens/manual/11-comparativa-pedido.webp" alt="Um pedido só (1), no modo Comparativa (2). Depois, enviar (3)." width="760">

<sub>Figura 14. Um pedido só (1), no modo Comparativa (2). Depois, enviar (3).</sub>

> [!NOTE]
> **Exemplo.** Quais são os pontos controvertidos deste processo? Indique a prova de cada um.

### O resultado

As respostas aparecem lado a lado. Leia o que coincide e, principalmente, o que diverge.

<img src="imagens/manual/12-comparativa-resultado.webp" alt="As três análises lado a lado. O botão Gerar síntese (1) fica no alto." width="760">

<sub>Figura 15. As três análises lado a lado. O botão <b>Gerar síntese</b> (1) fica no alto.</sub>

### Juntar tudo em uma síntese

1. Clique em **Gerar síntese**.
2. Escolha quem redige: ChatGPT, Claude ou Gemini.
3. Abra a aba da síntese, no alto.

<img src="imagens/manual/13-sintese-menu.webp" alt="Escolha qual IA redige a síntese." width="350">

<sub>Figura 16. Escolha qual IA redige a síntese.</sub>

<img src="imagens/manual/14-sintese.webp" alt="A síntese mostra onde as IAs concordam, onde divergem e o que os autos dizem." width="760">

<sub>Figura 17. A síntese mostra onde as IAs concordam, onde divergem e o que os autos dizem.</sub>

> [!WARNING]
> **Atenção.** Três IAs concordarem não é prova. Elas podem errar juntas. Confira as fontes.
>
> A Comparativa só aparece em conversa nova e gasta um pouco de cada assinatura.

## 8. Segunda opinião

_Uma IA já respondeu. Você pede a outra que confira._

1. Embaixo da resposta, clique em **Segunda opinião**.
2. Escolha o tipo de conferência.
3. Escolha a IA que vai conferir.

<img src="imagens/manual/20-segunda-opiniao-menu.webp" alt="Os dois tipos de segunda opinião." width="760">

<sub>Figura 18. Os dois tipos de segunda opinião.</sub>

| Tipo                      | O que acontece                                                                     | Quando usar                           |
| ------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------- |
| **Revisar esta resposta** | A outra IA lê a resposta e confere nos documentos. É como a revisão de uma minuta. | Para achar erros e omissões.          |
| **Análise independente**  | A outra IA recebe a mesma pergunta e não sabe da primeira conclusão.               | Para ver se ela chega ao mesmo lugar. |

<img src="imagens/manual/21-segunda-opiniao.webp" alt="À esquerda, a resposta. À direita, a revisão feita pelo Gemini." width="760">

<sub>Figura 19. À esquerda, a resposta. À direita, a revisão feita pelo Gemini.</sub>

> [!NOTE]
> **O que a revisão encontrou.** Aqui a revisão achou uma falha: o resumo não dizia que a ré **mudou de endereço**. A próxima intimação iria para o lugar errado.

## 9. Colaborativa: uma chefe e a equipe

_Você fala com uma IA só. Ela divide o serviço com as outras e entrega tudo junto._

Imagine que você pede um relatório à chefe de secretaria. Ela passa uma parte a um colega e outra parte a outro. Depois confere e entrega um relatório só.

Na Colaborativa é igual:

- A **chefe** é a IA que está no botão do modelo.
- As **ajudantes** são as IAs citadas dentro do pedido.
- Você conversa só com a chefe.

### Como fazer

1. Abra uma **Nova conversa** no processo.
2. No modo, escolha **Colaborativa** (2). Um texto pronto aparece no campo.
3. No fim do texto está escrito **O que eu preciso:**. Escreva ali o seu pedido (1).
4. Envie (4).

<img src="imagens/manual/15-colaborativa-pedido.webp" alt="Escreva depois de O que eu preciso: (1). O modo é Colaborativa (2) e a chefe é o modelo escolhido (3)." width="760">

<sub>Figura 20. Escreva depois de <b>O que eu preciso:</b> (1). O modo é Colaborativa (2) e a chefe é o modelo escolhido (3).</sub>

> [!NOTE]
> **Exemplo.** O que eu preciso: levante as partes e monte a linha do tempo.

### Enquanto elas trabalham

A tela mostra cada parte e quem ficou com ela. Você não precisa fazer nada.

<img src="imagens/manual/16-colaborativa-dividindo.webp" alt="O Gemini levanta as partes. O Claude monta a linha do tempo." width="760">

<sub>Figura 21. O Gemini levanta as partes. O Claude monta a linha do tempo.</sub>

### O resultado

<img src="imagens/manual/17-colaborativa-resultado.webp" alt="A chefe junta tudo e diz o que cada IA fez." width="760">

<sub>Figura 22. A chefe junta tudo e diz o que cada IA fez.</sub>

### Ver o que cada ajudante fez

1. Clique em **Trabalhou por**, no alto da resposta.
2. Clique na parte que você quer ver: a do Gemini (1) ou a do Claude (2).

<img src="imagens/manual/18-ajudantes.webp" alt="As partes do serviço: Gemini (1) e Claude (2)." width="760">

<sub>Figura 23. As partes do serviço: Gemini (1) e Claude (2).</sub>

<img src="imagens/manual/19-conversa-do-ajudante.webp" alt="A conversa da ajudante abre à direita." width="760">

<sub>Figura 24. A conversa da ajudante abre à direita.</sub>

### Você escolhe quem faz o quê

O texto pronto é só um começo. Apague e escreva do seu jeito.

Para chamar uma IA, digite **@** e as primeiras letras do nome. Exemplo: **@gem**. Escolha na lista o modelo que aparece no alto.

<img src="imagens/manual/23-arroba.webp" alt="Ao digitar @gem, a lista mostra os modelos do Gemini." width="760">

<sub>Figura 25. Ao digitar <b>@gem</b>, a lista mostra os modelos do Gemini.</sub>

> [!NOTE]
> **Exemplo.** **@Gemini Neon**: levante as partes, com endereço, telefone e advogado.
>
> **@Claude Haiku 5.5**: monte a linha do tempo.
>
> Depois confira nos documentos o que cada um trouxer e junte em uma resposta só.

### Pedir que usem uma integração

Tem uma integração, como a do PJe? Escreva o **nome dela** no pedido. Não precisa de **@**.

> [!NOTE]
> **Exemplo.** **@Gemini Neon**: use a integração **pje** e levante as partes do processo.
>
> **@Claude Haiku 5.5**: use a integração **pje** e monte a linha do tempo com as movimentações.

O nome é o que está em **Configurações**, em **Integrações**. As ajudantes usam as mesmas integrações da chefe.

> [!None]
> **O que é um subagente.** Subagente é a ajudante. É o colega que recebeu uma parte do serviço, fez e devolveu.

## 10. Trocar a IA, o modelo e o raciocínio

_Nada é fixo. Você escolhe quem responde e quanto ela pensa._

1. Clique no nome do modelo, no campo de mensagem.
2. À esquerda, clique no símbolo da IA: ChatGPT, Claude ou Gemini.
3. No meio, escolha o modelo.
4. À direita, escolha o **Raciocínio**: Baixo, Médio ou Alto.

<img src="imagens/manual/22-trocar-modelo.webp" alt="IAs à esquerda, modelos no meio e raciocínio à direita." width="680">

<sub>Figura 26. IAs à esquerda, modelos no meio e raciocínio à direita.</sub>

| Raciocínio | Como é                         | Bom para                            |
| ---------- | ------------------------------ | ----------------------------------- |
| **Baixo**  | Responde rápido e gasta menos. | Resumo simples, extrair dados.      |
| **Médio**  | Equilíbrio.                    | A maior parte do serviço.           |
| **Alto**   | Pensa mais e demora mais.      | Prescrição, provas, minuta difícil. |

### E na Colaborativa?

- **Trocar a chefe**: troque o modelo no botão, como acima.
- **Trocar uma ajudante**: clique no nome dela, no texto (1), e escolha outro modelo na lista.
- **Retirar uma ajudante**: clique no nome dela e em **Retirar da mensagem** (2).
- **Acrescentar uma ajudante**: digite **@** e as primeiras letras do modelo.
- **Mudar o raciocínio da ajudante**: escreva no pedido. Exemplo: **use raciocínio alto**.

<img src="imagens/manual/25-trocar-ajudante.webp" alt="Clique no nome da ajudante (1). A lista abre ali mesmo. Para dispensar, use Retirar da mensagem (2)." width="760">

<sub>Figura 27. Clique no nome da ajudante (1). A lista abre ali mesmo. Para dispensar, use <b>Retirar da mensagem</b> (2).</sub>

> [!TIP]
> **Dica.** Os modelos da lista dependem da sua assinatura e mudam com o tempo. Os nomes das telas deste manual são exemplos.

## 11. Criando seus pedidos prontos

_Escreva uma vez. Use em todos os processos._

Você pode guardar um pedido e até dizer qual IA faz cada parte.

### Criar um pedido

1. Na barra da esquerda, clique em **Biblioteca**.
2. Clique em **Novo pedido** (1).

<img src="imagens/manual/40-biblioteca.webp" alt="A Biblioteca, com o botão Novo pedido (1)." width="760">

<sub>Figura 28. A Biblioteca, com o botão <b>Novo pedido</b> (1).</sub>

3. Dê um nome curto (1).
4. Escreva o que a IA deve fazer (2).
5. Clique em **Salvar** (3).

<img src="imagens/manual/41-novo-pedido.webp" alt="Nome (1), o que pedir (2) e salvar (3)." width="700">

<sub>Figura 29. Nome (1), o que pedir (2) e salvar (3).</sub>

### Fixar a IA de cada parte

Dentro do pedido, escreva o **código do modelo**:

| IA           | Escreva assim                          |
| ------------ | -------------------------------------- |
| Gemini Neon  | **model:antigravity/gemini-4-neon**    |
| Claude Haiku | **model:claudeAgent/claude-haiku-5-5** |

> [!TIP]
> **Dica.** Não sabe o código do modelo? Em uma conversa, digite **@**, escolha o modelo e copie o texto. Depois cole no pedido.

> [!NOTE]
> **Pedido pronto: Análise em equipe.** Peça ao **model:antigravity/gemini-4-neon** que levante as partes, com endereço, telefone e advogado.
>
> Peça ao **model:claudeAgent/claude-haiku-5-5** que monte a linha do tempo.
>
> Depois confira nos documentos o que cada um trouxer e junte em uma resposta só, com as fontes.

### Usar o pedido

Na conversa, digite **/** e o começo do nome. Ou clique no botão dele, embaixo do campo.

<img src="imagens/manual/42-usar-pedido.webp" alt="Digite /partes e escolha o pedido." width="760">

<sub>Figura 30. Digite <b>/partes</b> e escolha o pedido.</sub>

<img src="imagens/manual/43-pedido-com-gemini.webp" alt="O Gemini levantou as partes e a IA principal conferiu." width="760">

<sub>Figura 31. O Gemini levantou as partes e a IA principal conferiu.</sub>

### Instalar uma habilidade em todas as IAs

Uma **habilidade** é um roteiro pronto, feito por você ou por outra pessoa. Ela pode trazer programas, como um que conta prazos. Vem em um arquivo **.zip** ou **.skill**, ou em uma pasta.

1. Na barra da esquerda, clique em **Biblioteca**.
2. Desça até **Habilidades das suas IAs**.
3. Clique em **Instalar em todas as IAs** e escolha o arquivo ou a pasta.
4. Leia o aviso. Ele diz o nome, para quais IAs ela vai e quais programas traz.
5. Clique em **Confirmar**.

Pronto. Abra uma conversa nova, digite **$** e escolha a habilidade.

- **Tem duas contas da mesma IA?** Ela vai para as duas.
- **Ligou outra IA depois?** Clique em **Instalar onde falta**, ao lado da habilidade.
- **Chegou uma versão nova?** Instale por cima. O aplicativo pergunta antes de trocar.
- **Não quer mais?** Clique na lixeira. Ela sai de todas as IAs.

As habilidades que você já tinha em cada IA continuam lá. O aplicativo não as troca nem as apaga.

> [!WARNING]
> **Atenção.** Uma habilidade dá ordens às suas IAs, e os programas dela rodam no seu computador. Instale só o que vier de quem você confia.

> [!TIP]
> **Dica.** A habilidade é só um texto, sem programas? Você também pode usar **Importar**, no alto da Biblioteca. Ela vira um pedido pronto, com botão e **/**.

Este recurso existe a partir da versão 0.1.25. Por enquanto, só no Windows.

## 12. Análise em massa

_Como em um mutirão: um pedido só, para vários processos de uma vez._

Funciona assim:

1. Você diz **quais processos** e escreve **um pedido**.
2. O aplicativo abre **uma conversa para cada processo**.
3. As respostas se reúnem em **uma tabela**.
4. No fim, uma IA junta tudo em **um relatório**.

### Onde estão os processos?

É a primeira pergunta da tela. Há três respostas:

| Escolha                           | Quando usar                                          | O que você faz                                                                |
| --------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------- |
| **No sistema do tribunal**        | Os autos estão no PJe, no Eproc ou em outro sistema. | Cola os números. A integração abre os autos.                                  |
| **Em uma pasta deste computador** | Você já baixou os PDFs.                              | Escolhe a pasta e marca os documentos. Cada PDF ou subpasta vira uma análise. |
| **Já estão no aplicativo**        | Os processos estão na barra da esquerda.             | Marca os processos na lista.                                                  |

### Pelo sistema do tribunal

Este é o caminho mais usado. Você precisa de uma integração ligada (veja o capítulo **Integrações**).

1. Clique em **Análise em massa**, na barra da esquerda.
2. Deixe marcado **No sistema do tribunal** (1).
3. Cole os números dos processos (2). Pode ser uma coluna de planilha ou um texto qualquer: só os números são lidos.
4. Escolha um pedido pronto (3) ou escreva o seu.
5. Marque a IA (4) e clique em **Iniciar** (5).

<img src="imagens/manual/53-massa-integracao.webp" alt="Primeiro, de onde vêm os processos (1) e os números (2)." width="760">

<sub>Figura 32. Primeiro, de onde vêm os processos (1) e os números (2).</sub>

<img src="imagens/manual/53-massa-integracao-33.webp" alt="Depois, o pedido (3), a IA (4) e iniciar (5)." width="760">

<sub>Figura 33. Depois, o pedido (3), a IA (4) e iniciar (5).</sub>

- Não tem a lista? Clique em **Pedir a lista a uma IA**. Diga quais processos quer, por exemplo os conclusos há mais de cem dias. Depois copie a resposta e cole aqui.
- Número com dígito errado fica de fora, e o aplicativo avisa qual é.
- Número repetido conta uma vez só.

> [!WARNING]
> **Atenção.** Não inclua processo em segredo de justiça. O que a integração lê é enviado à IA que você escolheu.

### Por uma pasta de PDFs

1. Marque **Em uma pasta deste computador** (1).
2. Escolha a pasta. Se ela não estiver na lista, use **Adicionar outra pasta**.
3. Marque os documentos, um a um ou todos de uma vez (2).
4. Escolha o pedido e a IA e clique em **Iniciar**, como na figura anterior.

<img src="imagens/manual/50-massa-montar.webp" alt="A pasta (1) e o botão que marca ou limpa todos os documentos (2)." width="760">

<sub>Figura 34. A pasta (1) e o botão que marca ou limpa todos os documentos (2).</sub>

### Acompanhar e ler

Cada processo ganha uma linha. Clique em **Ler aqui** para ver a resposta na própria tabela. O botão vira **Fechar** (1). Clique na situação para abrir a conversa inteira.

<img src="imagens/manual/51-massa-resultado.webp" alt="A resposta aberta na tabela. Consolidar resultados (2) junta todas." width="760">

<sub>Figura 35. A resposta aberta na tabela. <b>Consolidar resultados</b> (2) junta todas.</sub>

- Andam **até três** ao mesmo tempo. O resto espera na fila.
- **Deixe o aplicativo aberto** até terminar.
- Você pode **pausar** a fila e continuar depois.
- Se aparecer **esperando você**, abra a conversa e responda.

### Juntar em um relatório só

Clique em **Consolidar resultados** (2) e escolha a IA. Ela reúne tudo e aponta por onde começar.

<img src="imagens/manual/52-massa-consolidado.webp" alt="Quatro processos em um quadro, com a ordem de prioridade." width="760">

<sub>Figura 36. Quatro processos em um quadro, com a ordem de prioridade.</sub>

> [!TIP]
> **Dica.** Comece com três ou quatro processos. Vinte processos com três IAs são sessenta análises, e cada uma gasta a sua assinatura.

## 13. Grupos e organização

_Grupo é uma capa que junta conversas do mesmo assunto._

A Comparativa, a segunda opinião e a análise em massa já criam o grupo sozinhas. Você também pode criar os seus.

### Criar um grupo

1. Clique com o **botão direito** na conversa.
2. Vá em **Organizar** e clique em **Adicionar ao grupo**.
3. Escreva um nome novo e clique em **Criar grupo**. Ou escolha um grupo que já existe.

<img src="imagens/manual/60-grupo-menu.webp" alt="O menu do botão direito, com a opção Organizar." width="700">

<sub>Figura 37. O menu do botão direito, com a opção <b>Organizar</b>.</sub>

<img src="imagens/manual/61-grupo-nome.webp" alt="Dê um nome ao grupo ou escolha um da lista." width="510">

<sub>Figura 38. Dê um nome ao grupo ou escolha um da lista.</sub>

> [!NOTE]
> **Ideias de grupo.** **Sentenças de dezembro**, **Réu preso**, **Mutirão de execução fiscal**.

### Manter a mesa limpa

| Opção         | O que faz                                          |
| ------------- | -------------------------------------------------- |
| **Favoritar** | Deixa a conversa no topo.                          |
| **Sobrestar** | Tira da frente por um tempo. Ela volta depois.     |
| **Concluir**  | Marca como resolvida. Vai para **Concluídas**.     |
| **Renomear**  | Troca o nome.                                      |
| **Arquivar**  | Guarda em **Arquivados**. Dá para trazer de volta. |
| **Excluir**   | Apaga a conversa. O aplicativo pede confirmação.   |

## 14. Minuta: do rascunho ao Word

_A IA rascunha. Você corrige no próprio aplicativo e baixa em Word, com o timbre._

### Colocar o timbre da unidade

Faça uma vez só:

1. Abra a **Biblioteca** e desça até **Timbre das minutas**.
2. Escreva o cabeçalho, uma linha para cada: tribunal, comarca e vara.
3. Escolha a imagem do brasão, em PNG ou JPG.
4. Escreva o rodapé, com endereço, telefone e e-mail.

<img src="imagens/manual/33-timbre.webp" alt="O timbre aparece ao lado enquanto você preenche." width="760">

<sub>Figura 39. O timbre aparece ao lado enquanto você preenche.</sub>

### Pedir a minuta

1. No processo, clique no pedido **Minuta**.
2. Diga qual ato você quer, se já souber. Exemplo: **despacho de intimação**.
3. Envie.

<img src="imagens/manual/30-pedido-minuta.webp" alt="O pedido de minuta, antes de enviar." width="760">

<sub>Figura 40. O pedido de minuta, antes de enviar.</sub>

<img src="imagens/manual/31-minuta-pronta.webp" alt="A minuta pronta. Baixe em Word (1) ou edite (2)." width="760">

<sub>Figura 41. A minuta pronta. Baixe em Word (1) ou edite (2).</sub>

> [!WARNING]
> **Atenção.** Onde faltar informação, a IA escreve **[PREENCHER: ...]**. Procure essas marcas antes de assinar.

### Editar ali mesmo

Clique em **Editar minuta**. À esquerda você escreve. À direita você vê como fica.

<img src="imagens/manual/32-editar-minuta.webp" alt="O editor, com três saídas: copiar (1), salvar (2) e Word (3)." width="760">

<sub>Figura 42. O editor, com três saídas: copiar (1), salvar (2) e Word (3).</sub>

| Nº  | Botão                           | O que faz                                                  |
| --- | ------------------------------- | ---------------------------------------------------------- |
| 1   | **Copiar com formatação**       | Copia para colar em outro editor, com negritos e títulos.  |
| 2   | **Salvar na pasta do processo** | Guarda o arquivo do Word na pasta **Minutas** do processo. |
| 3   | **Baixar em Word**              | Baixa o arquivo do Word, com o timbre.                     |

Os asteriscos no texto marcam o negrito. Você não precisa digitar: selecione a palavra e clique em **B**.

<img src="imagens/manual/34-minuta-word.webp" alt="O arquivo aberto no Word, com brasão, cabeçalho e rodapé." width="538">

<sub>Figura 43. O arquivo aberto no Word, com brasão, cabeçalho e rodapé.</sub>

> [!WARNING]
> **Atenção.** Colar no editor do PJe ainda não foi testado. Na primeira vez, confira se a formatação chegou inteira.

## 15. Integrações: ligar o PJe e outros sistemas

_A integração é um balcão. A IA pede, o outro sistema responde._

O nome técnico é **MCP**. Você só precisa do **endereço** da integração, que quem a criou informa.

### Adicionar

1. Clique em **Integrações**, na barra da esquerda.
2. Clique em **Adicionar integração** (1).

<img src="imagens/manual/70-integracoes.webp" alt="A tela de integrações." width="760">

<sub>Figura 44. A tela de integrações.</sub>

3. Escreva um nome curto (1). É ele que você vai citar nos pedidos. Exemplo: **pje**.
4. Cole o endereço (2).
5. Deixe **Somente consulta** (3). Assim a IA lê, mas não altera nada.
6. Deixe **Só para alterar dados** (4). Assim ela consulta sem ficar perguntando.
7. Clique em **Adicionar integração** (5).

<img src="imagens/manual/71-nova-integracao.webp" alt="Nome (1), endereço (2), o que pode fazer (3), quando perguntar (4) e adicionar (5)." width="602">

<sub>Figura 45. Nome (1), endereço (2), o que pode fazer (3), quando perguntar (4) e adicionar (5).</sub>

Se a integração pedir login, a página dela abre no navegador. Entre, autorize e volte ao aplicativo. Trate a chave da integração como uma senha: não mostre em print.

### Usar

> [!NOTE]
> **Exemplo.** Use a integração **pje** e diga quais foram os três últimos atos do processo.

> [!TIP]
> **Dica.** Vários processos de uma vez? Use a **Análise em massa** e escolha **No sistema do tribunal**.

### Já tinha integrações nas suas IAs?

Elas aparecem em **Encontradas nas suas IAs**, na mesma tela. Clique para trazer cada uma para o aplicativo.

> [!WARNING]
> **Atenção.** Enquanto você não trouxer, a integração segue as regras da outra ferramenta. Ela pode pedir autorização a cada uso e não fica limitada a somente consulta.

## 16. Autorizações

_A IA trabalha sozinha. Antes de alterar dados em um sistema de fora, ela pergunta._

### Quando aparece o cartão

<img src="imagens/manual/24-autorizacao.webp" alt="Leia o que ela quer fazer. Depois, Autorizar (1) ou Recusar (2)." width="760">

<sub>Figura 46. Leia o que ela quer fazer. Depois, <b>Autorizar</b> (1) ou <b>Recusar</b> (2).</sub>

| O que a IA quer fazer                                           | Pede autorização?                                |
| --------------------------------------------------------------- | ------------------------------------------------ |
| Usar um recurso do próprio aplicativo, como chamar uma ajudante | **Não**                                          |
| Consultar uma integração                                        | **Não**, se estiver em **Só para alterar dados** |
| Alterar dados por uma integração                                | **Sim**                                          |
| Ler a pasta, criar uma minuta ou rodar um comando de rotina     | **Não**                                          |
| Fazer algo fora do que você pediu                               | O revisor da própria IA barra ou pergunta        |

### Escolher o modo de permissão

O padrão é o **Automático**. Para mudar em uma conversa nova, clique em **Automático**, embaixo do campo de mensagem.

Em uma conversa já aberta, clique no nome do modelo. As permissões ficam no fim da lista.

<img src="imagens/manual/83-permissoes.webp" alt="Os quatro símbolos são os quatro modos, na ordem da tabela." width="760">

<sub>Figura 47. Os quatro símbolos são os quatro modos, na ordem da tabela.</sub>

| Modo                  | O que muda                                                                         |
| --------------------- | ---------------------------------------------------------------------------------- |
| **Supervisionado**    | Pede licença antes de agir no computador ou alterar documentos.                    |
| **Autorizar edições** | Altera documentos sem perguntar. Pede licença para o resto.                        |
| **Automático**        | Trabalha sozinha. Um revisor da própria IA barra o que foge do pedido. É o padrão. |
| **Acesso total**      | Não pergunta nada. Use só com documentos em que você confia.                       |

> [!TIP]
> **Dica.** Conversa antiga ainda pergunta? Ela guardou o modo de quando nasceu. Clique em **Supervisionado** e escolha **Automático**.

> [!WARNING]
> **Atenção.** O revisor ajuda, mas não é garantia. Guarde uma cópia dos documentos originais.
>
> Se uma integração puder alterar dados, o Gemini volta a perguntar tudo naquela conversa. O ChatGPT e o Claude perguntam só o necessário.

## 17. Sigilo e dados pessoais

_Marcou como sigiloso, o aplicativo não envia às IAs._

> [!WARNING]
> **Atenção.** Os documentos que a IA lê são enviados à empresa dela: OpenAI, Anthropic ou Google.
>
> Antes de usar com processo real, confira as normas do seu tribunal ou escritório.

### Processo inteiro sigiloso

Ao adicionar o processo, marque **Processo sigiloso**. O aplicativo bloqueia todo envio às IAs naquele espaço até você tirar a marca.

### Só um documento

1. Abra o painel da direita e clique em **Arquivos**.
2. Clique com o **botão direito** no documento.
3. Escolha **Marcar como sigiloso**.

<img src="imagens/manual/80-sigiloso-menu.webp" alt="O menu do documento, com as duas opções de proteção no fim." width="545">

<sub>Figura 48. O menu do documento, com as duas opções de proteção no fim.</sub>

O documento vai para uma pasta separada, onde as IAs não procuram. Para trazer de volta, use **Liberar para as IAs**.

### Fazer uma cópia sem dados pessoais

Com esse recurso, a IA trabalha em uma cópia, com marcas como **[ENDEREÇO 1]** no lugar dos dados.

1. Clique com o botão direito no documento.
2. Escolha **Gerar cópia sem dados pessoais**.
3. Confira a prévia. Clique nos nomes que faltarem para tirá-los também.
4. Clique em **Salvar cópia**.
5. Marque o original como sigiloso, para as IAs lerem só a cópia.

<img src="imagens/manual/81-copia-sem-dados.webp" alt="A prévia é feita no seu computador, sem IA. Aqui, falta tirar o nome Daniel Hipotético." width="760">

<sub>Figura 49. A prévia é feita no seu computador, sem IA. Aqui, falta tirar o nome <b>Daniel Hipotético</b>.</sub>

> [!WARNING]
> **Atenção.** A busca é automática e pode deixar passar algum dado. Leia a prévia inteira antes de salvar.

## 18. Um processo do começo ao fim

_Vamos juntar tudo em um caso só, dos PDFs até a minuta no Word._

### O caso

Ana contratou com a empresa Comércio Modelo uma reforma em duas parcelas. Ana diz que a segunda não foi paga. A empresa diz que pagou tudo e que a pintura tinha defeito.

A pasta tem seis documentos: petição inicial, contrato, contestação, recibo, certidão do oficial e ata de audiência.

### Etapa 1. Entender o processo

**Modo:** Individual. **Pedido:** clique em **Resumo**.

> [!NOTE]
> **O que apareceu.** A autora cobra R$ 4.000,00, a segunda parcela. O recibo prova só a primeira. A audiência terminou sem acordo.

**Você confere:** clique em **Recibo, p. 1** e leia o trecho em amarelo.

### Etapa 2. Pedir uma revisão

**Botão:** Segunda opinião, **Revisar esta resposta**, com o Gemini.

> [!NOTE]
> **O que apareceu.** O resumo não disse que a ré mudou de endereço. A certidão do oficial traz o endereço novo.

**Você confere:** abra a certidão e anote o endereço certo para as próximas intimações.

### Etapa 3. Ouvir as três IAs sobre a dúvida principal

**Modo:** Comparativa. **Pedido:**

> [!NOTE]
> **Exemplo.** Quais são os pontos controvertidos deste processo? Indique a prova de cada um.

| IA          | O que apontou                                       |
| ----------- | --------------------------------------------------- |
| **ChatGPT** | Pagamento da segunda parcela e defeito na pintura.  |
| **Claude**  | Os mesmos dois pontos e também a multa do contrato. |
| **Gemini**  | Os mesmos dois pontos e o endereço novo da ré.      |

**Depois:** clique em **Gerar síntese**. Ela junta os pontos: quitação, defeito e multa, que depende da quitação.

**Você confere:** só o Claude falou da multa. Abra a cláusula 3ª do contrato e veja se é isso mesmo.

### Etapa 4. Dividir o trabalho braçal

**Modo:** Colaborativa. **Pedido:**

> [!NOTE]
> **Exemplo.** O que eu preciso: levante as partes e monte a linha do tempo.

O Gemini levanta as partes. O Claude monta a linha do tempo. O ChatGPT confere e entrega as duas tabelas juntas.

**Você confere:** use **Conferir as referências** e abra as que o aplicativo não localizar.

### Etapa 5. Fazer a minuta

**Modo:** Individual. **Pedido:** clique em **Minuta** e diga o ato.

> [!NOTE]
> **Exemplo.** Despacho: intime a ré para juntar o comprovante da segunda parcela em 15 dias. Depois, vista à autora.

1. Leia a minuta e confira as fontes.
2. Clique em **Editar minuta** e ajuste o texto.
3. Troque cada **[PREENCHER: ...]** pela informação certa.
4. Clique em **Baixar em Word**.

### Etapa 6. Conferência final

Antes de assinar, passe por esta lista:

- Nomes das partes e número do processo.
- Valores e datas, comparados com os documentos.
- Artigos de lei e julgados, conferidos no site oficial.
- Nenhuma marca **[PREENCHER]** sobrando.
- O texto diz o que **você** decidiu.

> [!WARNING]
> **Atenção.** As IAs podem inventar julgados e números de processo com aparência de verdadeiros. Nunca cite sem abrir a fonte oficial.

## 19. Problemas comuns

_Quase tudo se resolve em Configurações._

| O que acontece                                         | O que fazer                                                                                                            |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| A IA aparece como não conectada.                       | Abra **Configurações**, **Provedores**. Atualize a situação e entre de novo com a sua conta.                           |
| Na Comparativa falta uma IA.                           | Confira se ela está marcada na lista e se está conectada. O máximo é três.                                             |
| Não acho a Comparativa.                                | Ela só aparece em **conversa nova**.                                                                                   |
| Pede autorização para consultar uma integração.        | Veja se ela está em **Encontradas nas suas IAs** e traga para o aplicativo. Depois deixe em **Só para alterar dados**. |
| Pede autorização para listar a pasta ou rodar comando. | A conversa está em **Supervisionado**. Clique nesse nome, embaixo do campo de mensagem, e escolha **Automático**.      |
| O PDF é uma foto escaneada.                            | A IA pode errar mais, e a conferência das fontes não funciona. Use um PDF com texto (OCR), se tiver.                   |
| A IA diz que acabou o limite.                          | O limite é da sua assinatura. Espere renovar ou troque de IA no botão do modelo.                                       |
| A análise em massa parou.                              | Ela só anda com o aplicativo aberto. Abra de novo e continue a fila.                                                   |
| A integração não aparece na análise em massa.          | Ela precisa estar ligada em **Integrações**. Se está em **Encontradas nas suas IAs**, traga para o aplicativo.         |
| O ditado por voz não entende português.                | Vá em **Configurações**, **Voz**. Escolha um modelo que entenda português e deixe **Idioma da fala** em português.     |
| A habilidade não aparece quando digito **$**.          | Abra uma conversa nova. Depois veja, na **Biblioteca**, se ela está instalada na IA que você escolheu.                 |
| A resposta veio ruim.                                  | Diga o que faltou, aponte o documento com **@** ou aumente o raciocínio.                                               |

### Quem lê os documentos?

A própria IA. O Claude, o ChatGPT e o Gemini abrem os arquivos com as ferramentas deles.

- **Documento na pasta**: a IA abre o arquivo e lê.
- **Processo no tribunal**: a integração busca a peça e entrega o texto à IA.
- **Documento do Word ou planilha anexados**: o aplicativo transforma em texto antes de enviar.

O aplicativo não tem uma IA própria nem guarda os seus processos em um banco à parte.

## 20. Palavras da tela

_Um pequeno dicionário para tirar dúvidas._

| Palavra                          | Em português claro                                                     |
| -------------------------------- | ---------------------------------------------------------------------- |
| **Espaço de trabalho**           | A pasta de um processo, com documentos, conversas e minutas.           |
| **Conversa**                     | Um atendimento. Você pede, a IA responde e tudo fica guardado.         |
| **Provedor**                     | A empresa da IA: ChatGPT, Claude ou Gemini.                            |
| **Modelo**                       | Qual versão da IA vai trabalhar. É como escolher o servidor da equipe. |
| **Raciocínio**                   | Quanto a IA pensa antes de responder.                                  |
| **Agente**                       | A IA quando ela age: abre arquivo, pesquisa, cria documento.           |
| **Agente auxiliar ou subagente** | A ajudante que recebeu uma parte do serviço.                           |
| **Pedido pronto**                | Um pedido guardado, para usar com um clique ou com **/**.              |
| **Habilidade**                   | Um roteiro instalado na IA. Chama-se com **$**.                        |
| **Integração (MCP)**             | A ligação com um sistema de fora, como o PJe.                          |
| **Síntese**                      | O texto que junta as análises de várias IAs.                           |
| **Lote**                         | O conjunto de uma análise em massa.                                    |
| **Referência ou fonte**          | O documento e a página de onde saiu a informação.                      |

### Resumo de uma página

| Quero...                  | Faço assim                                         |
| ------------------------- | -------------------------------------------------- |
| Entender um processo      | Nova conversa, **Resumo**.                         |
| Achar um dado             | Pergunto e clico na fonte.                         |
| Três opiniões             | Modo **Comparativa** e **Gerar síntese**.          |
| Conferir uma resposta     | **Segunda opinião**.                               |
| Dividir um serviço grande | Modo **Colaborativa**.                             |
| Fazer muitos de uma vez   | **Análise em massa**.                              |
| Uma minuta no Word        | **Minuta**, **Editar minuta**, **Baixar em Word**. |
| Consultar o PJe           | Cito o nome da integração no pedido.               |
| Proteger um documento     | Botão direito, **Marcar como sigiloso**.           |
