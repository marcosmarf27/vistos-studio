<p align="center">
  <img src="./docs/vistos/imagens/simbolo.png" width="88" height="88" alt="Símbolo do Vistos Studio" />
</p>

<h1 align="center">Vistos Studio</h1>

<p align="center">
  <strong>Um processo. Múltiplas perspectivas.</strong><br />
  ChatGPT, Claude e Gemini analisando processos judiciais juntos, com as assinaturas que você já tem.
</p>

<p align="center">
  <a href="../../releases"><strong>Baixar</strong></a> ·
  <a href="./docs/vistos/MANUAL.md">Manual com imagens</a> ·
  <a href="./docs/vistos/PRIVACIDADE.md">Privacidade</a> ·
  <a href="../../issues">Problemas e sugestões</a>
</p>

<p align="center">
  <img src="./docs/vistos/imagens/comparativa.webp" width="920" alt="Tela do Vistos Studio com as análises do ChatGPT, do Claude e do Gemini lado a lado sobre a mesma pergunta" />
</p>

<p align="center"><sub>As telas desta página mostram processos fictícios e respostas de demonstração.</sub></p>

O Vistos Studio é um aplicativo gratuito para quem trabalha com processos: servidores, assessorias, advocacia. Você abre os autos, escreve o que precisa e escolhe quem faz: uma IA, três ao mesmo tempo ou uma equipe delas. Não é preciso saber programar.

Uma iniciativa TecJustiça.

## Baixar

Versões **de teste**: 0.1.25 para Windows e 0.1.24 para Mac.

| Seu computador       | Arquivo                                                                                                |
| -------------------- | ------------------------------------------------------------------------------------------------------ |
| Windows 10 ou 11     | [Vistos-Studio-0.1.25-x64.exe](../../releases/download/v0.1.25/Vistos-Studio-0.1.25-x64.exe)           |
| Mac com **chip** Apple | [Vistos-Studio-0.1.24-arm64.dmg](../../releases/download/v0.1.24/Vistos-Studio-0.1.24-arm64.dmg)     |
| Mac com **processador** Intel | [Vistos-Studio-0.1.24-x64.dmg](../../releases/download/v0.1.24/Vistos-Studio-0.1.24-x64.dmg)  |

Não sabe qual é o seu Mac? Clique no **menu Apple** e em **Sobre Este Mac**. Se aparecer **Chip**, é o primeiro. Se aparecer **Processador**, é o segundo.

### Na primeira vez

O computador vai avisar que não conhece o autor. Isso acontece porque o instalador ainda não tem assinatura digital.

- **Windows**: clique em **Mais informações** e em **Executar assim mesmo**.
- **Mac**: arraste o Vistos Studio para **Aplicativos** e tente abrir. Depois vá em **Ajustes do Sistema**, **Privacidade e Segurança**, e clique em **Abrir Mesmo Assim**.

Baixe sempre desta página. Um computador do trabalho pode bloquear a instalação: nesse caso, fale com a TI.

## O que você precisa ter

Uma conta em pelo menos uma destas IAs. O aplicativo ajuda a instalar e conectar.

| No Vistos Studio | Ferramenta oficial que faz a conexão                  |
| ---------------- | ----------------------------------------------------- |
| ChatGPT          | [Codex](https://developers.openai.com/codex/cli)      |
| Claude           | [Claude Code](https://claude.com/product/claude-code) |
| Gemini           | [Google Antigravity](https://antigravity.google)      |

Não é preciso chave de API. O Vistos Studio não vende acesso: modelos e limites dependem do plano contratado com cada empresa.

## O que ele faz

- **Comparativa**: até três IAs respondem sem ver a resposta das outras, e você compara.
- **Colaborativa**: uma IA coordena, divide o serviço com as outras e entrega tudo junto.
- **Análise em massa**: o mesmo pedido para vários processos, com as respostas em uma tabela.
- **Resposta com a fonte ao lado**: clique na referência e o documento abre na página citada.
- **Minuta no Word**: edite no aplicativo e baixe em `.docx`.
- **Integrações (MCP)**: ligue sistemas do tribunal. De fábrica, só para consulta.
- **Habilidades**: instale um roteiro pronto nas três IAs de uma vez. Por enquanto, só no Windows.

<img src="./docs/vistos/imagens/analise-em-massa.webp" width="860" alt="Análise em massa: escolha de onde estão os processos, números colados e pedido pronto" />

## Antes de usar em processo real

- **O que a IA lê é enviado à empresa dela**, inclusive os documentos que ela abrir. Marque o processo como **sigiloso** para bloquear o envio.
- **A IA erra.** Toda análise precisa ser conferida nos autos por quem responde por ela.
- **Não há declaração de conformidade** com a LGPD nem com normas do CNJ.
- **As conversas novas trabalham sozinhas**: a IA lê, cria arquivos e executa comandos sem perguntar a cada passo. Para autorizar cada um, escolha **Supervisionado**.
- **Não há atualização automática.** A cada versão nova, baixe e instale de novo.

Os detalhes estão em [Privacidade e autorizações](./docs/vistos/PRIVACIDADE.md).

## Código-fonte, licença e marcas

Esta página traz os instaladores e a documentação. O código-fonte é disponibilizado a quem apoia a TecJustiça.

O Vistos Studio é um projeto independente e **não oficial**, feito a partir do código do [T3 Code](https://github.com/pingdotgg/t3code), publicado sob a licença MIT. O aviso de direitos autorais original da T3 Tools Inc. está em [LICENSE](./LICENSE). Não há vínculo, patrocínio ou endosso da T3 Tools, Inc.

T3 Code e T3 Tools são marcas da T3 Tools, Inc. ChatGPT, Codex, Claude, Gemini e Antigravity são marcas das respectivas empresas, que também não têm vínculo com este projeto.
