# Dawnest

**Cuide do seu ninho, viva o seu dia.**

Dawnest é um jogo cozy para celular sobre trocar tempo de tela por vida de verdade. Em vez de rolar vídeos curtos sem perceber, você cumpre missões fora do celular, cuida de uma criaturinha que nasce de um ovo e vê a névoa que cobre o ninho clarear um pouquinho a cada dia vivido.

## A ideia

- Você monta o seu dia com missões reais escolhidas por você: ler, caminhar, organizar uma gaveta, ligar para alguém querido, cuidar de você.
- Cada dia vale 100 XP, divididos por você entre as suas missões, do seu jeito e no seu ritmo.
- Missões podem se repetir nos dias da semana que você marcar, como toda semana de segunda a sexta ou só aos domingos.
- A pausa digital é gradual e sem culpa: nada de bloqueio rígido, castigo ou perda de progresso. Dia difícil não apaga nada, porque a sequência conta dias de cuidado, e qualquer XP já conta.
- Concluir missões rende XP, faz o ovo crescer e juntar Brilhos, a moeda usada para enfeitar o ninho.

## Quem são os Nidins

Os Nidins são as criaturas do Dawnest. O nome vem de *nidus*, que significa ninho em latim. São criaturinhas guardiãs que nascem de ovos no Ninho e se alimentam dos momentos que o jogador vive fora do celular. Cada missão cumprida vira luz, e é essa luz que faz o ovo crescer, chocar e evoluir. A Névoa do Feed, que representa o tempo perdido rolando a tela, enfraquece os Nidins, e cada missão a empurra um pouco para longe.

Você não escolhe o seu ovo: um questionário de afinidade, rápido e sem respostas certas, indica qual Nidin combina com o seu momento. Ao nascer, quem escolhe o nome da criatura é você.

## As seis criaturas

| Criatura | Tipo | Passiva | Linha evolutiva |
| --- | --- | --- | --- |
| Lumí | Luz e Criatividade | Clarão Gentil | Lumí, Lumeia, Aurorina |
| Naiá | Água e Autocuidado | Maré Calma | Naiá, Maré, Serenata |
| Brotim | Natureza e Movimento | Passo Leve | Brotim, Brisal, Ventania |
| Dormim | Sono e Pausa digital | Noite Serena | Dormim, Luarina, Noctilua |
| Brasim | Fogo e Conexão | Brasa Amiga | Brasim, Chamim, Solara |
| Melim | Terra e Organização | Favo em Ordem | Melim, Melissa, Aurimel |

O ovo nasce depois das três primeiras missões. A primeira evolução chega no nível 10 e a forma guardiã, no nível 25. Nenhum Nidin é mais forte que outro: cada um floresce com um tipo de cuidado.

## O glossário

O Dawnest tem um glossário que funciona como um caderno de descobertas. Você vê os ovos logo no começo, mas não sabe o que sai de dentro deles. Quando um Nidin é desbloqueado, a entrada dele abre com nome, tipo, personalidade, missões favoritas, passiva e frases típicas. As evoluções ficam em silhueta, com o nome escondido, até a sua criatura evoluir de verdade para aquela forma. Curiosidade boa se alimenta com paciência.

## Personalidade e voz

- Enquanto ainda é um ovo, o Nidin não fala. Quem acompanha você é a narração do jogo, com observações curtas sobre o ovo, e cada espécie tem as suas: um ovo pode parecer bem e quentinho, outro pode brilhar, balançar de leve ou soltar faisquinhas quando uma missão é cumprida.
- Depois que nasce, cada forma tem as próprias frases. Filhote, forma jovem e forma guardiã falam de jeitos diferentes, porque a voz de cada criatura amadurece junto com ela, sempre a partir da personalidade escrita na ficha de cada Nidin.

## Estado do projeto

- Etapas 1 a 4 validadas: esqueleto do jogo, regras e banco local, questionário de afinidade com revelação do ovo e missões criadas pelo jogador, com categorias, ícones pixelados e recorrência por dia da semana.
- Etapa 5 construída: ninho vivo com a névoa clareando conforme o progresso, nascimento do Nidin com nome escolhido pelo jogador, evoluções nos níveis 10 e 25 e a aba de Glossário, com as entradas abrindo por desbloqueio.
- Etapa 6 construída: sons nos eventos do jogo e avisos simulados escritos na voz da criatura, sugerindo missões concretas do seu dia, com ritmo de avisos ajustável e horário de silêncio.
- Etapa 7 construída: a pausa digital chegou à versão web em modo simulado. Você escolhe quais aplicativos quer acompanhar, passa por 3 dias de observação sem julgamento e sem meta, e depois define uma meta gradual de redução, de 10% a 20%. Reduzir rende XP proporcional, e passar da meta não pune nada: sem perda de progresso e sem culpa. A medição real do tempo de uso vem só no Android, com o código nativo em Kotlin.
- Próximos passos: acabamento e o pacote Android de teste.
- Teste a versão web atual: [dawnest-4eg.pages.dev](https://dawnest-4eg.pages.dev)
- As especificações completas do jogo moram na pasta `docs` deste repositório.

## Tecnologia

- Flutter para a interface, as animações e as regras do jogo, com a mesma base servindo à versão web de testes e ao aplicativo Android.
- Kotlin nativo no Android para medir o tempo de uso dos aplicativos escolhidos, enviar notificações reais e mostrar a tela de pausa.
- Tudo local no aparelho no primeiro protótipo: sem conta, sem servidor e sem leitura do conteúdo de nenhum aplicativo. Só o tempo de uso dos apps que você escolher acompanhar.

## Créditos

Desenvolvido por 3lweth.
