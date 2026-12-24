# Privacidade e segurança

Este documento descreve o que o aplicativo faz. **Não é declaração de conformidade** com a LGPD nem com normas do CNJ: isso depende de validação específica.

## O que sai do computador

| Situação                                                   | Para onde vai                                                                                          |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Você faz uma pergunta                                      | Para a empresa da IA escolhida, com o que ela ler para responder, inclusive documentos abertos por ela |
| Você troca a IA da conversa                                | O andamento anterior vai para a nova IA                                                                |
| Você compara, pede segunda opinião, sintetiza ou consolida | O pedido e, na síntese, na consolidação e na revisão, as respostas anteriores vão para a IA escolhida  |
| Você escolhe o modo Colaborativa ou cita outra IA com `@`  | A IA da conversa pode repassar partes do trabalho às IAs citadas                                       |
| Você liga a limpeza do ditado, desligada de fábrica        | A transcrição e o rascunho vão para a IA configurada para isso, que pode não ser a da conversa         |
| Você liga uma integração (MCP)                             | O que a IA consultar passa pelo servidor da integração                                                 |

Telemetria, relatos, compartilhamento público e atualização pelo canal original estão desligados.

"Copiar" uma conversa gera um link `vistos-studio://`, que só abre neste aplicativo. No projeto original, o link passava pelo site deles, e o link de um pedido levava o próprio texto no endereço.

### Onde ficam os documentos

"Adicionar processo" cria a pasta em Documentos > Vistos Studio. Se o Windows guarda a pasta Documentos no **OneDrive**, o aplicativo usa a sua pasta de usuário (`C:\Users\<você>\Vistos Studio`), para os autos não irem à nuvem da Microsoft sem você decidir. Em troca, essa pasta não tem cópia automática. Para guardar em outro lugar, crie a pasta você mesmo e escolha "Usar essa pasta". Se ela estiver em um serviço de nuvem, os documentos seguem as regras desse serviço.

## Espaço de trabalho sigiloso

Marque **Processo sigiloso** ao adicionar o processo, ou **Sigiloso** nas configurações do espaço de trabalho. O servidor passa a recusar qualquer envio às IAs a partir dali: mensagem nova, mensagem que já estava na fila, tarefa agendada, comparação, lote e título. Retirar a marca pede confirmação. O bloqueio fica no servidor, então vale para qualquer tela.

O que a marca **não** faz:

- não interrompe uma resposta que já estava em andamento. Use Interromper antes de marcar;
- não apaga o que foi enviado antes;
- não impede que uma IA de **outro** espaço de trabalho abra os arquivos dessa pasta, se o caminho estiver ao alcance dela (veja "O que os modos de permissão garantem");
- não reconhece sozinha que um documento é sigiloso. Quem marca é a pessoa.

## Documento sigiloso

Na lista de arquivos, clique com o botão direito no documento e escolha **Marcar como sigiloso**. Ele sai da pasta do processo e vai para uma pasta visível ao lado, com o mesmo nome e o final "(sigilosos)". As IAs daquele espaço de trabalho deixam de encontrá-lo onde procuram documentos. A seção **Documentos sigilosos**, na mesma lista, mostra o que está lá e permite **Liberar para as IAs**, que devolve o arquivo ao lugar de origem.

Nenhum arquivo é apagado nem substituído. Se já houver outro com o mesmo nome no destino, o aplicativo avisa e não move.

O que a marca **não** faz:

- não desfaz o envio, se o documento já foi enviado ou lido em uma conversa;
- não alcança cópias, resumos e minutas feitos a partir dele;
- não tranca a pasta. Uma IA autorizada a ler fora da pasta do processo ainda poderia abri-la (veja "O que os modos de permissão garantem"). Ela recebe a instrução de não fazer isso, mas instrução não é barreira.

## Cópia sem dados pessoais

No mesmo menu, **Gerar cópia sem dados pessoais** lê um PDF com texto, um DOCX, um TXT ou um MD e grava, na mesma pasta, uma cópia em texto com rótulos como `[PESSOA 1]` e `[CPF 1]` no lugar dos dados. O mesmo dado recebe sempre o mesmo rótulo dentro do documento. Tudo acontece no computador, sem IA, e o original não muda.

**A detecção pode deixar passar dados.** Ela reconhece formatos conhecidos (documentos, contatos, endereços, contas, placas) e os nomes que você confirmar. O que ainda parece nome aparece como sugestão, para trocar com um clique. Confira a prévia antes de usar a cópia, em especial:

- nomes escritos de outro jeito, apelidos e pessoas que o aplicativo não sugeriu;
- detalhes que identificam alguém sem dizer o nome, como cargo raro, parentesco, data de nascimento ou cidade pequena;
- datas, valores, o número do processo e os números de peças, que ficam no texto;
- páginas digitalizadas: o que está só na imagem não vai para a cópia, e o aplicativo indica quais são.

A cópia não substitui o original. Enquanto ele estiver na pasta, as IAs podem abri-lo. Por isso, ao salvar, o aplicativo oferece marcá-lo como sigiloso.

## Uma IA não aciona outra por conta própria

No projeto original, um agente podia repassar o trabalho a outro provedor, ler conversas de outros projetos e criar conversas neles, tudo sem pedir. Aqui o servidor recusa, e só a mensagem escrita pela pessoa libera:

- **outra IA**: só depois de a pessoa citá-la na conversa, com `@` ou pelo modo Colaborativa. A IA que recebeu a tarefa não pode repassá-la a uma terceira;
- **outro espaço de trabalho**: só leitura, e só da conversa que a pessoa anexou à mensagem. De um espaço sigiloso, nem assim.

A autorização vale para a conversa em que a IA foi citada.

## Título das conversas

No projeto original, o título era gerado por um provedor global (o Codex, de fábrica), mesmo em conversa com outra IA, e uma falha fazia o aplicativo tentar outro provedor. Uma pergunta feita ao Claude podia chegar ao ChatGPT sem aviso. No Vistos Studio, o título vem da própria IA da conversa e não há troca automática. Comparações e lotes já nascem com título e não gastam chamada alguma.

## O que os modos de permissão garantem

De fábrica, as conversas novas nascem no **Automático**: a IA lê, cria arquivos e executa comandos sem perguntar, e um revisor do próprio provedor barra ou pergunta o que parece fugir do pedido. **O revisor não é garantia**: ele também é um modelo e pode errar. Não é o mesmo que "Acesso total", que não tem revisor.

Quem quiser autorizar cada alteração de arquivo e cada comando escolhe **Supervisionado**, na conversa ou como padrão, em Configurações. As conversas antigas mantêm o modo com que nasceram.

**Alterar dados por uma integração continua com a pessoa**, também no Automático, salvo se ela tiver escolhido "Nunca" naquela integração. Cada IA permite isso de um jeito:

- **ChatGPT**: na conversa que tem uma integração assim, o revisor deixa de ser a IA e passa a ser a pessoa. Os comandos seguem dentro da área restrita do sistema.
- **Claude**: só aquela integração pergunta. Se a versão instalada não souber separar, a conversa inteira volta a perguntar.
- **Gemini**: não há como separar uma integração das demais ações. A conversa inteira volta a perguntar.

**Não garante o isolamento de leitura.** As ferramentas oficiais podem ler arquivos fora da pasta do processo, e cada uma trata isso de um jeito. O aplicativo instrui a IA a ficar no espaço de trabalho, mas instrução não é barreira. Para separar processos sigilosos de verdade, use contas do Windows ou computadores diferentes.

As configurações pessoais do Claude Code e do Codex continuam valendo, inclusive permissões já concedidas nelas.

### Integrações (MCP)

Toda integração cadastrada no aplicativo nasce **somente consulta**. Entre a IA e a integração há um filtro: a IA só enxerga e só usa as ferramentas que a própria integração declara como de leitura. As demais somem da lista e, se forem chamadas, são recusadas sem chegar ao destino. Quem libera a alteração de dados é a pessoa, integração por integração.

Cada espaço de trabalho escolhe quais integrações usa e pode ter as próprias.

Limites do filtro:

- quem diz se uma ferramenta é de leitura é a própria integração. Uma que declare errado passa pelo filtro. Cadastre só as de origem confiável;
- ele **não alcança** as integrações cadastradas diretamente no Claude Code, no Codex ou no Antigravity, fora do Vistos Studio. Essas seguem as regras de cada ferramenta.

#### Autorizações

Os recursos do próprio aplicativo (delegar uma parte a outra IA, acompanhar o andamento, consultar os modelos) rodam sem perguntar no ChatGPT, no Claude e no Gemini, em qualquer modo de permissão. O limite deles fica no servidor: só alcançam as IAs que a pessoa citou na conversa e não saem do espaço de trabalho. Numa conversa restrita a leitura, continuam sujeitos às regras dela.

Cada integração diz quando a pessoa é consultada, em Configurações > Integrações:

| Opção                              | O que acontece                                                                                                                                    |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Só para alterar dados** (padrão) | As ferramentas de leitura são usadas direto. As que alteram, enviam ou apagam pedem autorização                                                   |
| **A cada uso**                     | Pergunta sempre, até para consultar                                                                                                               |
| **Nunca**                          | Nada é perguntado, nem para alterar. Só aparece quando a pessoa já liberou a alteração de dados, e não libera comandos nem arquivos do computador |

A escolha é da pessoa: as IAs não recebem ferramenta para mudá-la. Consultar sem perguntar significa que o conteúdo do pedido (um número de processo, um nome) segue para a integração sem nova confirmação. Quem quiser conferir cada envio escolhe "A cada uso".

Diferenças entre as IAs:

- **ChatGPT**: segue as três opções.
- **Claude**: segue as três. Uma regra de "perguntar sempre" nas configurações pessoais do Claude continua valendo.
- **Gemini**: o que libera sem perguntar vale para integração em somente consulta ou em "Nunca", e só quando o pedido do Gemini diz de qual integração se trata. Nos demais casos, quem decide perguntar é a ferramenta do Google. Conferido com uma integração real de consulta, que rodou sem perguntar.

As opções não alcançam as integrações cadastradas fora do Vistos Studio, nas configurações pessoais de cada IA, e estas podem perguntar a cada uso. O pedido de autorização mostra o nome da integração. Para que ela siga as opções, traga-a para o aplicativo em Configurações > Integrações > Encontradas nas suas IAs.

Em "Acesso total", nada é perguntado.

## Conteúdo não confiável

Documentos, páginas e respostas de ferramentas são tratados como material de análise. Todo agente recebe a regra de ignorar ordens encontradas ali, e os pedidos redigidos pelo aplicativo a repetem. Isso reduz o risco, mas não o elimina: a barreira real é a autorização humana antes de alterar ou executar.

### Habilidades

Uma habilidade instalada pela Biblioteca vale para **todas** as conversas daquela IA, inclusive fora do Vistos Studio. O texto dela é uma ordem, não um documento em análise, e os programas que ela traz rodam neste computador com as permissões da conversa. O aplicativo mostra a descrição e a lista de programas antes de instalar, mas não examina o que eles fazem. Instale só de quem você confia.

As IAs não recebem ferramenta para instalar ou remover habilidades. No modo Automático ou em "Acesso total", porém, uma IA ainda pode gravar arquivos por conta própria, como em qualquer pasta.

## Credenciais

- O login de cada IA fica com a ferramenta oficial dela. O aplicativo não captura nem copia esses tokens.
- Os segredos das integrações ficam na pasta de dados, protegidos pela conta do Windows, **sem criptografia própria**.
- A tela de Integrações oculta chaves e tokens que apareçam no endereço ou nos argumentos do servidor. No projeto original eles ficavam visíveis.

## Ainda não existe

- Anonimização automática do que é enviado. Hoje a pessoa gera a cópia e escolhe usá-la.
- Filtro de somente consulta para as integrações cadastradas fora do aplicativo.

Para processos em segredo de justiça, siga a norma do seu tribunal. A marca de sigilo evita o envio por engano, mas não substitui essa decisão.
