# Engenheiro Virtual para Automobilista 2

Engenheiro de corrida por voz, em português do Brasil. Você fala pelo rádio, ele responde e ajusta o box. Funciona sem internet e é gratuito.

## [⬇ Baixar o instalador](https://github.com/rogeripa/engenheiro-ams2/releases/latest)

Na página que abrir, clique em **EngenheiroAMS2-Instalador** (cerca de 195 MB).

> **Versão de teste.** Pode ter falhas. Experimente num treino antes de usar em uma corrida importante.

## O que ele faz

- **Box por voz:** pede a parada, ajusta combustível, pneus e reparos.
- **Quem está por perto:** nome, posição e distância de quem está à frente e atrás.
- **Um piloto pelo nome:** diga "piloto" e o sobrenome para saber a distância, se ele está chegando e se já parou.
- **Parada dos rivais:** avisa quando quem está logo à frente ou atrás entra no box, e como ele voltou.
- **Carro ao lado:** avisa quando há carro à esquerda ou à direita. Vem desligado: para ligar, diga "ativar observador".
- **Estratégia:** diz quando parar, quanto tempo leva a parada programada no menu e em que posição você voltaria.
- **Avisos automáticos:** largada, bandeiras, safety car, danos, pneus, combustível e ritmo.
- **Protesto:** guarda o momento da corrida e quem estava perto, para você rever no replay.

## Instalar

1. Baixe e abra o instalador. Não precisa de senha de administrador.
2. Se aparecer **"O Windows protegeu o computador"**, clique em **Mais informações** e em **Executar assim mesmo**. O aviso aparece porque o programa ainda não tem assinatura digital.
3. O engenheiro abre sozinho no fim e cria um atalho na área de trabalho.

**Você precisa de:** Windows 10 ou 11 de 64 bits, com o idioma português (Brasil) instalado; Automobilista 2 em português; e um microfone.

## Preparar o jogo (uma vez)

1. Em **Opções > Sistema > Shared Memory**, escolha **Project CARS 2**.
2. Em **Opções > Controles**, atribua estas teclas ao menu de bordo (ICM). Elas não podem estar em outra função, como acelerar ou frear.

   | Função no jogo | Tecla |
   |---|---|
   | Abrir o menu (In-Car Management) | Q |
   | Menu para cima | W |
   | Menu para baixo | S |
   | Menu para a esquerda | A |
   | Menu para a direita | D |
   | Pedir box (Request Pitstop) | F10 |

3. Feche o CrewChief, se você usa. Os dois falariam ao mesmo tempo.
4. O jogo já avisa de carro ao lado, com o **Observador**. Por isso, esses avisos do engenheiro vêm desligados. Se preferir os do engenheiro, diga "ativar observador" e desligue o Observador nas configurações do jogo, para não ouvir em dobro.

## Usar

1. Na janela do engenheiro, escolha o microfone.
2. Clique em **Botão de rádio** e aperte um botão do volante. Sem isso, o botão é a tecla **F9**.
3. Segure o botão, fale e solte. Comece com **"teste de rádio"**.

| Para | Diga, por exemplo |
|---|---|
| Parar | "box", "cancelar box" |
| Combustível | "trinta litros", "encher o tanque", "encher até o final" |
| Pneus e reparos | "trocar pneus", "reparar tudo" |
| Tudo junto | "box, vinte litros e trocar pneus" |
| Adversários | "quem está na frente", "quem está atrás", "ameaça" |
| Um piloto | "piloto Rogério" (o sobrenome que aparece na tela) |
| Estratégia | "quando devo parar", "tempo de parada", "se eu parar agora" |
| Carro | "quanta gasolina", "como estão os pneus", "danos" |
| Protesto | "protesto" |
| Falar menos ou mais | "falar menos", "falar mais" |

Se você mudar o menu de box com a mão, diga **"como está a parada"** para o engenheiro ler de novo.

Todos os comandos estão no botão **O que posso falar?**, na janela, e no [manual do piloto (PDF)](MANUAL.pdf).

## Se algo não funcionar

- **Voz baixa perto do som do carro:** aumente o **Volume da voz** na janela, até 300%. O volume do AMS2 muda só o som do jogo.
- **Ele não ajusta o box:** confira as teclas acima. O jogo precisa estar em português e na frente das outras janelas.
- **Não recebe dados do jogo:** confira a opção Shared Memory e entre na pista.
- **Outros problemas:** feche o engenheiro e abra **Testar o programa** no menu Iniciar. No fim, ele mostra onde salvou o arquivo `autoteste.txt`.

Conte o que aconteceu em [Issues](https://github.com/rogeripa/engenheiro-ams2/issues): o que você falou, o que ele respondeu e o conteúdo do `autoteste.txt`. O texto da conversa fica em `%APPDATA%\Engenheiro AMS2\diagnostico\conversa.txt` e ajuda a descobrir o que ele entendeu errado. É preciso ter conta no GitHub, e o que você escrever ali fica público.

## Sugestões

Na janela do engenheiro, clique em **Enviar conversa por e-mail**. Ele salva a conversa na área de trabalho e abre o seu e-mail já endereçado: anexe o arquivo, conte o que pode melhorar e envie.

## Privacidade

A voz e o reconhecimento de fala rodam no seu computador. O programa não envia áudio nem dados da corrida. O texto da conversa fica gravado só no seu computador, e o áudio não é gravado. Para não gravar o texto, desmarque **Gravar a conversa** na janela. Ao abrir, ele só consulta esta página do GitHub para saber se há versão nova, sem mandar dados seus. Para desligar a consulta, feche o engenheiro e troque `procurar_atualizacao` para `false` em `%APPDATA%\Engenheiro AMS2\config.json`.

## Atualizar ou remover

- **Atualizar:** quando sai uma versão nova, aparece o botão **Atualizar** no alto da janela. Clique nele: o engenheiro baixa, atualiza e abre de novo. Da versão 0.9.3 ou anterior, baixe o instalador e instale por cima, sem desinstalar. Nos dois casos, sua configuração, seus protestos e os tempos medidos são mantidos.
- **Remover:** Configurações > Aplicativos > Engenheiro AMS2 > Desinstalar. Seus dados ficam em `%APPDATA%\Engenheiro AMS2`; apague essa pasta se não quiser guardá-los.

## Licenças

O engenheiro é gratuito para uso, mas não é código aberto. A voz é gerada por um programa separado, o VozFaber, sob a licença GPL 3; o código-fonte dele vem na pasta `voz` da instalação. As outras licenças estão na pasta `licencas`.

Projeto independente, sem ligação com a Reiza Studios.
