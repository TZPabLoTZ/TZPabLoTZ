<p><img src="./assets/capa.svg" width="100%" alt="Pablo Henrique. Farm de código. Carry de produto. Cena em pixel art de um dev caminhando à noite até o Commit e Café"></p>

Sou o Pablo, desenvolvedor na [Strawti](https://strawti.com.br) desde 2020. Faço o app em Flutter, o painel em React ou Next.js e o banco em Supabase ou Firebase.

Desde 2024 foram mais de 1.800 commits em 38 repositórios, quase todos privados, a maioria de clientes. Aqui está a parte que posso contar.

<!-- CONTATO: ponha seu e-mail abaixo e apague esta linha e a última deste bloco
**Fale comigo:** [seuemail@exemplo.com](mailto:seuemail@exemplo.com)
-->

## Projetos meus

### Vitrio, painel de preços para TV

<p><img src="./assets/painel-tv.webp" width="100%" alt="Quadro de preços de bebidas em uma TV, ao lado do app de celular que edita os mesmos preços"></p>

O dono muda o preço no celular e a TV do balcão atualiza em até 10 segundos. O app encontra as TVs LG e Samsung no Wi-Fi e abre o painel nelas, sem pendrive e sem aparelho extra. A versão em 3D travava o navegador da TV, então a que vai ao ar usa só animação em CSS.

Flutter, Firebase Realtime Database, webOS, Tizen

### Tá Anotado, caixa e fiado

<p><img src="./assets/ta-anotado.webp" width="100%" alt="Quatro telas do app: lista de quem deve, conta de um cliente, cobrança pelo WhatsApp e registro de pagamento"></p>

Livro-caixa para pequeno negócio. Cada venda é gravada primeiro no aparelho e sobe para a nuvem depois, então nada se perde quando a internet cai. Quando o cliente paga o fiado, a dívida baixa e o dinheiro entra no caixa numa ação só, e apagar o pagamento desfaz os dois lados. São mais de 400 testes automatizados.

Flutter, Bloc, Drift, Supabase

### Loja de carnes em 3D

<p><img src="./assets/loja-3d.webp" width="100%" alt="Duas cenas do site: picanha sendo fatiada por uma faca e a mesma peça na grelha"></p>

Site de pedidos para o chef churrasqueiro Denilson.B. Conforme a página rola, a picanha é fatiada, recebe sal e vai para a brasa. O cliente monta o pedido por quilo em uma balança de açougue, também em 3D, e o próprio site gera o código Pix com o valor e o número do pedido. A loja ainda está em teste.

Three.js, JavaScript, Firebase Hosting

### Vibe Coding

RPG de celular sobre a vida de um dev, na linha de Stardew Valley. Para ganhar dinheiro, você completa e conserta código Flutter de verdade. A cidade tem 16 lugares, e a capa desta página saiu de lá. Ainda é um protótipo.

Flutter, Flame

### Varanda, ponto e estoque

Relógio de ponto em que a hora vem do banco de dados, nunca do computador da loja. Depois de gravada, a batida não pode ser editada nem com a chave de administrador: um trigger do Postgres recusa. A correção entra como registro novo, com autor e justificativa.

React, TypeScript, Supabase

### Gastos de Mercado

A foto do cupom vira uma lista de compras com preço. A IA lê, e o código refaz a conta: quantidade vezes preço, descontos, soma dos itens e dígito do código de barras. Quando a cota de um modelo acaba, a função passa para o próximo, até o sétimo.

JavaScript, Supabase Edge Functions, Gemini

### Tradutor do chat do Dota 2

Lê o chat na tela e traduz do russo para o português. Várias letras são iguais nos dois alfabetos, e por isso "мид" saía como "mug". Resolvi lendo a tela duas vezes, uma em cada idioma, e escolhendo a melhor leitura linha por linha. Tudo roda fora do jogo.

Python, Tesseract

### Dota Mentor

Você informa o Steam ID e ele puxa suas últimas partidas. Compara farm, mortes e dano com uma referência para o seu rank, mostra o que muda entre as vitórias e as derrotas e fecha com uma meta para a semana. Dá para baixar em PDF. É um protótipo.

Next.js, Supabase, OpenDota

### BellaMesa

Rede social para quem gosta de montar mesa posta. Tem feed, stories, conversa em tempo real, cursos e painéis para salvar ideias, com app para Android e iPhone.

React, TypeScript, Capacitor, Supabase

### Bastion

Cofre de arquivos para computador, sem servidor. Cada arquivo tem a própria chave AES-256-GCM, e a chave mestra sai da senha com Argon2id. Ainda está em construção.

Rust, Tauri, React

## Trabalho para clientes

Sem código e sem nome quando o projeto não é público.

| Área                                 | O que eu faço                                                                                                                                                                                                                                                  |
| :------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mobilidade**                  | App de corridas para motorista e passageiro, com corrida em tempo real e servidor de rotas próprio (OSRM). Com o endereço do mapa errado, o servidor baixava uma página HTML e quebrava. Agora a instalação confere a assinatura do arquivo antes de usar. |
| **Transporte de funcionários** | Em equipe, no app, no painel e nas funções do banco. Fiz o lembrete de viagem e o bônus mensal dos motoristas.                                                                                                                                               |
| **Entregas**                    | App e painel que ligam quem precisa enviar a quem já vai viajar. Sou o autor da maior parte dos dois.                                                                                                                                                          |
| **Eventos**                     | App [Festit](https://github.com/TZPabLoTZ/TZPabLoTZ.github.io), com convites e confirmação de presença. Sou o principal autor do código.                                                                                                                     |
| **Cidades**                     | Município Na Mão, app e painel que ligam o morador à prefeitura. Feito em React com Capacitor.                                                                                                                                                               |

## Com o que eu trabalho

**App:** Flutter, Dart, GetX, Bloc, Capacitor
**Web:** React, Next.js, TypeScript, Tailwind
**Banco e backend:** Supabase (Postgres, RLS, Edge Functions), Firebase, Node.js
**Entrega:** Docker, GitHub Actions, Google Play, App Store

Uso o Claude Code no dia a dia. Nos projetos maiores, um `CLAUDE.md` diz o que o agente não pode fazer, como rodar commit ou escrever no banco de produção.

Fora do código, jogo Dota 2 de offlaner.
