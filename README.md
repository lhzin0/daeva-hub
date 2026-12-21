<div align="center">

<img src="imagens/capa.jpg" alt="Daeva Hub no celular: Início, perfil e a janela de uma peça" width="100%" />

# Daeva Hub

**Companheiro de AION 2 para Android**, com uma ponte para Windows que leva moedas, armazém e rotina do PC ao celular.

[Baixar a versão 0.2.0](../../releases/latest) · [O que ele faz](#o-que-ele-faz) · [Ponte do PC](#ponte-do-pc) · [Fontes e créditos](#fontes-e-créditos)

</div>

> Projeto de fã, sem vínculo com a NCSOFT nem com os sites usados como fonte. Esta é a primeira versão pública: espere arestas.

## Baixar

| Arquivo | Para quê | Precisa de |
|---|---|---|
| `DaevaHub-0.2.0.apk` | O app | Android 8.0 ou mais novo |
| `DaevaHubBridge.exe` | A ponte do PC (opcional) | Windows 10 ou 11 e o Questlog Desktop |

1. No celular, abra a [versão mais recente](../../releases/latest) e baixe o APK.
2. Ao abrir o arquivo, o Android pede permissão para instalar apps dessa origem. Permita e instale.
3. Abra o app, busque seu personagem pelo nome e toque em **Fixar**.

Depois disso, o app avisa no Início quando sair uma versão nova. Toque em **Baixar**, abra o arquivo e instale por cima, sem desinstalar, para manter seus dados.

O app funciona sem a ponte. Sem ela, ficam de fora as moedas, o armazém e a rotina marcada no Questlog.

## O que ele faz

### Personagens e perfil
<img src="imagens/perfil.jpg" alt="Equipamento, linhas de uma peça e Daevanion" width="100%" />

- Busca por nome e região, com até 6 personagens fixados e troca rápida entre eles.
- Nível do item e poder, comparados com os melhores jogadores da sua classe e da sua faixa.
- Cada peça equipada abre uma janela com o que melhorar, em que ordem, e o que os tops usam.
- Linhas de cada peça: o que rerolar e quais habilidades do build buscar.
- Tabuleiros de Daevanion com os nós que faltam.
- Retrato do personagem em tela cheia, para compartilhar ou salvar.

### Skills
<img src="imagens/skills.jpg" alt="Onde subir as skills, passo a passo de uma skill e builds" width="100%" />

- Onde subir cada skill até o nível dos tops: treino, Daevanion ou peças.
- Passo a passo de cada skill, com o que já está no máximo e o que falta.
- Builds de habilidades para chefe, farm e PvP.

### Meta dos tops
<img src="imagens/meta.jpg" alt="Meta dos tops: equipamento, skills e DPS" width="100%" />

- O que os melhores de cada classe usam, por região e faixa de poder.
- Equipamento, arcanas, skills e Daevanion mais usados.
- Seu DPS em cada chefe comparado à média dos tops.

### Rotina, avisos e novidades
<img src="imagens/rotina.jpg" alt="Rotina, Agenda e Novidades" width="100%" />

- Tarefas diárias e semanais com contagem até o reset, que funcionam sem internet.
- Agenda com eventos oficiais e lembretes seus.
- Avisos de reset, eventos e notícias, com antecedência e silêncio noturno. O Android pode atrasar alguns.
- Notícias oficiais do jogo, com filtros.
- Widget da rotina para a tela inicial.

### Cofre
<img src="imagens/cofre.jpg" alt="Mercado, objetivos e criação de itens" width="100%" />

- Moedas e armazém do Questlog, pela ponte do PC.
- Preços do mercado do seu servidor e do Mundial: o menor anúncio de cada item, não o valor de venda.
- Objetivos com o que falta e quanto custa, e receitas de criação com os materiais.

## Ponte do PC

<img src="imagens/ponte-parear.png" alt="Janela de parear, com QR code e código de 6 números" width="300" align="right" />

O **Daeva Hub Bridge** lê os arquivos que o Questlog Desktop salva no PC e os entrega ao celular pelo Wi-Fi da casa. **Ele não mexe no jogo nem no Questlog.**

1. Abra o `DaevaHubBridge.exe` e clique em **Instalar**.
2. Se o Windows perguntar, permita o acesso em **rede privada**.
3. No celular: **Configurações › Ponte do PC › Ler QR code**, ou digite o código de 6 números.

Celular e PC precisam estar no mesmo Wi-Fi. Depois de instalada, a ponte fica na bandeja, perto do relógio. Para remover: Configurações do Windows › Aplicativos.

O programa não tem assinatura digital paga, então o Windows pode mostrar "O Windows protegeu o computador". Confira o SHA-256 na página da versão antes de escolher **Mais informações › Executar assim mesmo**.

<br clear="both" />

## Privacidade

- Não há conta, anúncio nem servidor do Daeva Hub. Favoritos, rotina, objetivos e anotações ficam no seu aparelho.
- O app consulta os sites listados abaixo. Eles recebem o que qualquer página recebe, como seu IP e o personagem que você buscou.
- Para avisar de versões novas, o app consulta o GitHub a cada poucas horas, quando está aberto.
- A ponte só responde na sua rede. Depois do pareamento, cada pedido do celular vai assinado com uma chave própria do seu PC.
- A conexão entre celular e PC não é criptografada. Use numa rede de confiança.
- Para mostrar nomes e ícones dos itens, a ponte consulta o questlog.gg.

## Fontes e créditos

O Daeva Hub existe por causa destes projetos. Os dados pertencem a eles.

| Fonte | O que vem dela |
|---|---|
| [Aion 2 Coach](https://coach.scaryel.com) | Perfis, comparação com os tops, plano de melhoria de cada peça e as páginas do site mostradas no app |
| [AION 2 · NCSOFT](https://aion2.plaync.com) | Ficha oficial dos equipamentos, retratos dos personagens e ícones do jogo |
| [metabot.gg](https://metabot.gg) | Builds de classe, rotações, macros, textos das habilidades e horários de chefes |
| [Questlog](https://questlog.gg/aion-2) | Nomes em português, ícones de itens e, pelo Questlog Desktop, moedas, armazém e rotina |
| [aion2.exchange](https://aion2.exchange) | Preços do mercado por servidor (projeto voluntário) |
| [Steam](https://store.steampowered.com/app/3393110) | Notícias, atualizações e eventos oficiais |

**Fontes tipográficas:** Daeva Astral, derivada da [Playfair Display](https://github.com/clauseggers/Playfair-Display), e [Raleway](https://fonts.google.com/specimen/Raleway), ambas sob a [SIL Open Font License 1.1](licencas/).

**Bibliotecas:** Jetpack Compose, Material 3 e AndroidX WebKit (Google, Apache 2.0) · [Haze](https://github.com/chrisbanes/haze) (Chris Banes, Apache 2.0) · leitor de QR do Google Play services.

É responsável por uma dessas fontes e quer mudar ou retirar algo? [Abra uma issue](../../issues).

## Problemas e sugestões

Abra uma [issue](../../issues) com o modelo do celular, a versão do Android e o que aconteceu. Não publique códigos de pareamento nem dados pessoais.

## Licença

Este repositório distribui os pacotes prontos; o código-fonte não é aberto. O uso é gratuito e pessoal: veja [LICENSE](LICENSE).

AION 2 e suas imagens são da NCSOFT.
