Essa página é atualizada a cada modificação e atualização do projeto. Ela serve principalmente para manter registrado todas as adições e modificações que forem sendo realizadas, assim como créditos necessários, para me facilitar de escrever o relatório de projeto no futuro.

# 0 - Mecânicas base
### Busca pelo tutorial certo

Para o projeto funcionar, ele precisa basicamente de um mapa (a praça) em que o usuário consegue colocar e mover itens por ali (o mobiliário urbano). A ideia original era entregar apenas um protótipo para essa disciplina, porém um protótipo no Figma não permite que a principal interação ocorra: o usuário não seria capaz de efetivamente colocar os itens onde ele quisesse no mapa, apenas onde o mobiliário já estivessem definidos previamente no protótipo. O plano então partiu para desenvolver em Unity o programa, considerando que eu já tinha alguma experiência prévia com ele, mas não muito extensa. O problema, então, era desenvolver um programa de considerável complexidade sem ter muito conhecimento de programação; a solução veio de um tipo de jogo que, a primeira vista, parece bastante diferente: os Tower Defense.

Tower Defense é uma categoria de jogos em que o jogador precisa posicionar várias torres no mapa, que atiram nos inimigos que estão um caminho entre elas, tentando a todo custo atravessar o mapa completo. Por mais que a temática de guerra seja muito diferente do proposto nesse projeto, a base do gameplay é bem similar: ambos os jogos possuem um mapa e itens que você deve posicionar nele. O plano então, para contornar minha falta de conhecimento técnico para programar esse projeto, foi de utilizar tutoriais gratuitos de Tower Defense disponíveis na internet e modificá-los, colocando itens de mobiliário urbano no lugar das armas e o mapa das praças no lugar de um campo de batalha.

O primeiro tutorial considerado foi a [cena de exemplo da própria Unity](https://assetstore.unity.com/packages/essentials/tutorial-projects/tower-defense-template-107692), usada pela empresa para mostrar do que a game engine é capaz. Esse template, por ser usado pela própria empresa como exemplo, é complexo demais, apresentando efeitos e mecânicas muito elaboradas que seriam muito difíceis de polir e reduzir para usar nesse projeto.

Encontrei então, nas minhas pesquisas, um tutorial que prometia ser ainda melhor do que os de Tower Defense, um guia para construir um simples construtor de cidades no Unity. Comecei a acompanhar então a [série de vídeos](https://youtu.be/8ayFCDbfIIM) do canal Sunny Valley Studios, porém esse guia também acabou sendo deixado de lado. A maneira como o código ia sendo construído era muito matemática, se utilizando demasiadamente de contas e cálculos fora do meu nível de compreensão para cumprir as tarefas básicas. Sem entender o código não seria possível editá-lo posteriormente, então voltei para a busca por um novo tutorial na internet.

### Primeiro conceito

Foi aí que encontrei a série de vídeos [How to make a Tower Defense in Unity (2021)](https://youtu.be/ytauir6XLc8) do canal [Rytech](https://www.youtube.com/c/RytechWasTaken). Esse vídeo possuía de cara uma vantagem grande em relação aos outros dois, que era a maneira como os elementos são posicionados no mapa. Enquanto que todos os outros guias e vídeos que eu encontrei se utilizavam de um grid fixo, em que o jogador precisava posicionar seus itens em uma tabela de quadradinhos pré-definidos, nesse vídeo os objetos são colocados de forma livre pelo mapa, abrindo muito mais opções e maneiras de posicionamento do mobiliário. Além disso, por mais que o código não seja simples, ele é escrito de uma maneira que, pessoalmente, eu achei muito mais compreensível, o que possibilita que edições sejam feitas no futuro para transformar esse Tower Defense no editor de praças desejado.

Depois de alguns dias, o tutorial foi concluído. Eu segui do vídeo todos os trechos sobre a edição e posicionamento de itens no mapa, enquanto ignorei os vídeos sobre armas, inimigos e combate, já que esses não são usados no projeto. No fim, o programa ficou assim:

Cheguei então a uma etapa em que era possível mover a câmera pelo ambiente e posicionar os itens em qualquer lugar disponível do mapa, sendo o posicionamento bloqueado se o item estiver sobre um caminho ou sobre outro objeto colocado anteriormente.

![image](https://user-images.githubusercontent.com/47862856/188480402-ae14010a-6f6e-4efc-9a80-d0424e0b5281.png)
Vídeo: https://user-images.githubusercontent.com/47862856/187093543-41407d9b-74b6-4d2d-9cb8-a542bdd8f604.mp4

### Mudança para a praça real

Com a interação base funcionando em um cenário fictício, o desenvolvimento partiu então para o uso do cenário real, a praça Barão de Corumbá, na plataforma. Para isso, foi utilizada a primeira metade do tutorial em vídeo [Create any City in Blender in 20 Minutes](https://youtu.be/NW_djQS_N8U), do canal [CG Geek](https://www.youtube.com/c/CGGeek). Nele, utilizando os dados do Open Street Map por meio de serviços como o Mapbox, foi gerado um clone do relevo e de alguns prédios da região selecionada. O primeiro problema encontrado foi que diversos prédios estão faltando, deixando vazios no mapa, e os que foram importados possuem geometria muito simples e erros na altura. Esses detalhes vão ser corrigidos mais para frente do projeto, já que por enquanto a proposta é apenas validar as mecânicas básicas do sistema.

As ferramentas do teste anterior foram replicadas aqui, e com uma praça moldada no Blender, o mesmo sistema funciona agora em uma mini cópia virtual da região da Tijuca:

![image](https://user-images.githubusercontent.com/47862856/188480701-d617a626-e2f8-47ba-ac68-54ad495c8b23.png)
Vídeo: https://user-images.githubusercontent.com/47862856/187093559-42a0c4cb-9c6d-4a2e-9e74-4cd813e69b56.mp4

***

### Recomeço de novo

Por mais que o tutorial anterior parecesse promissor, ele trabalhava apenas a movimentação e posicionamento dos objetos no cenário e nada além. Com o andamento do desenvolvimento, percebi uma série de funções que a plataforma precisaria ter, como mover ou deletar um objeto já posicionado, rotacionar os elementos, movimentação da câmera, dentre outras questões. Foi aí que encontrei ao acaso, enquanto navegava na internet por lazer, um diferente tutorial, que cobria todas essas questões e ainda adicionava outras: o vídeo [How to make a simple BUILDING SYSTEM in Unity C#!](https://youtu.be/YuGabUUSqlE) do canal [Ludorem Studios](https://www.youtube.com/channel/UCSMlisHHCZ_-ewoDO1FVtvw).

Ao concluir a série de três tutoriais, possuía uma cópia exata do projeto desenvolvido no guia do canal. Nele é possível adicionar e mover os objetos, selecionar aqueles já posicionados, adicionando uma linha branca ao redor para destacar, e rotacionar os itens.

| ![Screenshot_20220904-142520_rePraa](https://user-images.githubusercontent.com/47862856/188484672-2928857e-c10e-46d2-acbb-f1ca4bedd1bf.jpg) | ![Screenshot_20220904-142527_rePraa](https://user-images.githubusercontent.com/47862856/188484705-4f7d8366-dfb6-474a-8aca-dd40250e0df4.jpg) |
| --- | --- |
| Mapa para posicionamento de objetos | Menu de seleção de um objeto |

### Ida à praça 2

Seguindo o mesmo processo da versão anterior, o passo seguinte foi novamente mudar a ambientação do projeto para a praça escolhida.

| ![Screenshot_20220904-140946_rePraa](https://user-images.githubusercontent.com/47862856/188488069-562ba48e-c23c-4357-8dd7-9bbd806c9bb6.jpg) | ![Screenshot_20220904-140955_rePraa](https://user-images.githubusercontent.com/47862856/188488072-dc766577-bc2a-4d69-a5e9-17b7300d5320.jpg) |
| --- | --- |
| Mapa alterado para a praça real | Menu de seleção da gangorra |

Vídeo: https://user-images.githubusercontent.com/47862856/189159277-7fce7f5b-7d98-4455-8e06-c34db2aa7946.mp4

### Adição do mobiliário

| ![Screenshot_20220905-190546_rePraa](https://user-images.githubusercontent.com/47862856/188516413-8d5b91e9-8f49-46aa-b131-98c24e60dfb6.jpg) | ![Screenshot_20220905-190600_rePraa](https://user-images.githubusercontent.com/47862856/188516421-21481399-ecdc-4110-8592-962afdd489f6.jpg) |
| --- | --- |
| Adição de outras peças do mobiliário | Menu de seleção do poste |


### Teste do menu móvel

![Screenshot_20220908-075852_rePraa](https://user-images.githubusercontent.com/47862856/189158850-54ba3c94-f137-4463-9e41-2f78fd031539.jpg)

| ![Screenshot_20220908-080005_rePraa](https://user-images.githubusercontent.com/47862856/189158934-36fe1123-abdd-4fed-9b1f-fc0a8b74753a.jpg) | ![Screenshot_20220908-080018_rePraa](https://user-images.githubusercontent.com/47862856/189158950-2610d881-4e65-4f9d-899c-be8540c80115.jpg) |
| --- | --- |
| Menu móvel próximo do objeto selecionado | Menu longe do objeto pelo zoom da câmera alterado |

Vídeo: https://user-images.githubusercontent.com/47862856/189159293-48e13b44-661f-480f-9fa0-9cdb851003cc.mp4

### Mudanças na interface

| ![Screenshot_20220908-105413_rePraa](https://user-images.githubusercontent.com/47862856/189346931-f23ff6fb-bcb3-443f-8f57-b73c3e8452f9.jpg) | ![Screenshot_20220908-142941_rePraa](https://user-images.githubusercontent.com/47862856/189346944-bebf932a-a1b1-4142-97f9-eba625f6b954.jpg) |
| --- | --- |
| Menu de objetos e seleção movido e reorganizados | Objeto banco adicionado junto da nova interface |

Lançamento da versão 0.0.1-alpha: https://github.com/Feliperpvieira/rePraca/releases/tag/v0.0.1-alpha

### Praça com jardim

| ![Screenshot_20220919-124613_rePraa](https://user-images.githubusercontent.com/47862856/191060559-7a928931-dcad-4959-92df-9a9429d80ea4.jpg) | ![Screenshot_20220909-221418_rePraa](https://user-images.githubusercontent.com/47862856/191060547-a6bc0d9a-5414-41d4-8fee-e263d7b2896f.jpg) |
| --- | --- |
| Praça com jardim nas proporções reais | Praça e jardim ocupados com móveis |

### Movimento da câmera com objetos

Até agora não era possível mover a câmera enquanto movia um objeto, pois o deslize do dedo para arrastar o objeto de um ponto a outro acabava movimentando a câmera no sentido oposto. O código foi então modificado e agora possui 2 diferentes formas de movimentação: a tradicional, que ocorre quando não há nenhum objeto sendo movido e funciona pelo arrastar do dedo na tela; e a nova maneira, que ocorre quando você movimenta um objeto. Nela, a câmera se movimenta de acordo com o canto da tela que o seu dedo está, ou seja, se você estiver arrastando o dedo para o topo da tela, a câmera irá se mover para o topo.

Vídeo: https://user-images.githubusercontent.com/47862856/191061107-463cd800-689d-4b63-8a02-3d5a779afb82.mp4

# 1 - Interface
Com as principais mecânicas da base da plataforma já funcionais, foi hora de partir para a melhoria da interface e parte gráfica do aplicativo.

### Ícones por palavras

| ![Screenshot_20220919-125052_rePraa](https://user-images.githubusercontent.com/47862856/191062516-3000e176-9945-40b1-a593-b646c54d9941.jpg) | ![Screenshot_20220919-125057_rePraa](https://user-images.githubusercontent.com/47862856/191062525-054ee165-7999-47e4-a10a-1574f9dc8d4c.jpg) |
| --- | --- |
| Botão de informação e edição ao selecionar objeto | Botões para remover, girar e posicionar objetos |

A lista de objetos para serem posicionados foi movido para dentro do botão "Objetos +" no topo da tela. Essa tela ainda está em estágio primário:

![Screenshot_20220919-125104_rePraa](https://user-images.githubusercontent.com/47862856/191062529-635effb5-1448-48ff-9943-ff7c479b7b96.jpg)

### Botões de sistema X objetos
A interface passou por novas mudanças. A tipografia foi alterada para Cabin e o botão de Adicionar + objetos foi movido para o canto inferior direito, abrindo o espaço no topo da tela para os botões de status do sistema: informações, dia e noite, ângulo de câmera e concluir.

![image](https://user-images.githubusercontent.com/47862856/195988404-1a0131fa-025c-4bae-b783-c450a9ca1015.png)

A tela de adicionar objetos sofreu leves ajustes e agora possui um scroll horizontal. Ela ainda está longe de concluída.

![image](https://user-images.githubusercontent.com/47862856/195988451-335acec6-32ad-41ec-8b8b-9ce82d163b8c.png)

### Ângulo de câmera
O botão de alterar ângulo de câmera agora está funcional e varia a visão entre topo (90⁰) e inclinado (40⁰)

Vídeo: https://user-images.githubusercontent.com/47862856/195900306-30e7eba7-e35f-40c1-951e-05aee2913237.mp4

### Novos objetos 
Escorrega e bicicletário em U invertido adicionados

![image](https://user-images.githubusercontent.com/47862856/195989342-32118f8e-821f-4dc3-bfe1-9c05cacc031d.png)

### Atualizado para Android Adaptive Icons 

| ![icon antes](https://user-images.githubusercontent.com/47862856/195990721-4e437346-0d8a-4866-933d-e4862e31c8c0.jpg) | ![icon depois](https://user-images.githubusercontent.com/47862856/195990722-1bcd9df5-ab69-4a43-a12b-cfb0f26b0f97.jpg) |
| --- | --- |
| Antes | Depois |

O ícone agora é construído por um ícone em primeiro plano e um fundo atrás, separados, que são montados pelo Android
| ![3-mesa](https://user-images.githubusercontent.com/47862856/195990774-1b434b78-63a4-41b1-b0b2-84f63443179f.png) | ![3-fundo](https://user-images.githubusercontent.com/47862856/195990768-4de7f226-5f31-491d-b7d3-88cd441c21f4.png) |
| --- | --- |
| Ícone | Fundo |

### Dia e noite, Noite e dia

| ![image](https://user-images.githubusercontent.com/47862856/196052365-0f6cb11d-f148-4b55-b6d0-86d9c227c992.png) | ![image](https://user-images.githubusercontent.com/47862856/196052369-6a9424ae-25ce-4194-bcbe-631dc278e009.png) |
| --- | --- |
| Dia | Noite |
Vídeo: https://youtu.be/02aII1p8VhA

### Ficha de informações
![Screenshot_20221027-094544_rePraa](https://user-images.githubusercontent.com/47862856/200204470-ff4feb49-e801-4a2c-a4fe-16e125c78c2b.jpg)
![Screenshot_20221027-094557_rePraa](https://user-images.githubusercontent.com/47862856/200204481-53cca5ed-ae21-4b80-a2ae-4c596a210a36.jpg)
Vídeo: https://youtu.be/2DXhBzQ76hg

Ajuste posterior:

![Screenshot_20221103-124849_rePraa](https://user-images.githubusercontent.com/47862856/200204738-0cd7154d-a220-4b2f-b174-affd64728777.jpg)


### Captura da praça
![Screenshot_20221103-124857_rePraa](https://user-images.githubusercontent.com/47862856/200204720-ab50af43-7928-47f2-98a4-ac6f663c2a27.jpg)

Tela reformulada posteriormente:
![Screenshot_20221125-173609_rePraa](https://user-images.githubusercontent.com/47862856/204054751-b4cc7de3-c8b6-45ce-9da9-3f83a14ba26b.jpg)

### Informações da praça
![Screenshot_20221106-134308_rePraa](https://user-images.githubusercontent.com/47862856/200204762-12eec9ec-ae6c-45cf-8438-ed2f2d70019c.jpg)

Adição do menu:
![Screenshot_20221125-175121_rePraa](https://user-images.githubusercontent.com/47862856/204054766-63e70ece-7a19-40b0-b51d-cfc4f81b44db.jpg)

### Guia de ajuda
![Screenshot_20221125-175132_rePraa](https://user-images.githubusercontent.com/47862856/204054780-7397fd55-f508-4457-915f-1f924f6008d7.jpg)

### Novos objetos
![Screenshot_20221106-173632_rePraa](https://user-images.githubusercontent.com/47862856/200204775-b73ddacd-b80f-489f-b19c-d8ed18003f2e.jpg)

### Splash screen refeita
![Screenshot_20221125-173457_rePraa](https://user-images.githubusercontent.com/47862856/204054807-69d90acf-13d8-41e3-bfad-8cfec4cceeb8.jpg)

### Tela inicial
![Screenshot_20221125-173503_rePraa](https://user-images.githubusercontent.com/47862856/204054819-fefc5056-012a-410e-b20a-41779c2c0077.jpg)

### Ainda mais objetos
![Screenshot_20221125-180213_rePraa](https://user-images.githubusercontent.com/47862856/204055108-e395e76b-abef-416c-8c0d-8675a705800d.jpg)

v0.2.0-beta lançada
https://github.com/Feliperpvieira/rePraca/releases/tag/v0.2.0-beta

Vídeo: https://youtu.be/WHm0KwVIdy4?list=PLVfOx-8w-BCbejEK0nGP93X7UIQ96n0Fp

# 2 - Aqui, de novo: dessa vez para acabar
### Envio das praças para a nuvem
O demo day, na faculdade, foi feito com o envio das praças de forma manual. As imagens eram salvas na galeria do tablet que estava disponível para uso e, quando havia uma pausa, eu enviava as fotos para o servidor. Depois o site que eu desenvolvi coletava automaticamente todas as imagens e exibia, então bastava um refresh na página e elas iriam aparecer ali. Claro que, para a dinâmica do dia de testes, em que havia apenas um dispositivo e poucas pessoas, isso era o suficiente, mas nunca para um lançamento oficial.
Pois bem, agora 3 anos depois, com a magia da IA consegui resolver o que eu, pessoalmente, não resolvia: compreender como que faz para a conexão ao servidor funcionar. Com uma ajuda aqui e ali, agora finalmente essa etapa está concluída: ao clicar em Concluir e exportar, a imagem E a lista de dados de tudo adicionado na praça são enviados para um servidor remoto.
<img width="2280" height="1080" alt="Screenshot_20260629_142033_rePraa" src="https://github.com/user-attachments/assets/ed4ac814-8763-4fd8-96c6-6241348e17d7" />
Vídeo: https://youtu.be/WvjXkMh-hnE

### Animações da UI e ajustes visuais
Agora que o principal desafio técnico estava concluído, foi o momento de avançar então para que a interface ficasse do jeito desejado. Com a biblioteca LeanTween, adicionei animações para os principais momentos do flow de uso, dando ainda mais vida e personalidade para a experiência. A ideia aqui, lembrando, é de incentivar ao usuário que ele imagine a sua praça do jeito que quiser, sem auto censura, e essa sensação de jogo, agora fortalecida pelas animações quase cartoon, são um incentivador desse potencial de que não precisamos nos reter com burocracias imaginárias, podemos sonhar nossa cidade do jeito que quisermos.

Além disso, também atualizei a aparência do painel com as informações dos objetos, deixando as informações muito mais visíveis graças a uma nova hierarquia e ao uso de elementos visuais ao invés de apenas texto. Por fim, também está funcional o último elemento da UI que ainda não funcionava: a tag de nome, que aparece ao selecionar um objeto já posicionado, agora leva o usuário para a tela do objeto no menu de adição de itens, permitindo consultar todas suas informações e adicionar cópias se assim quiser.

<img width="2280" height="1080" alt="Screenshot_20260629_142700_rePraa" src="https://github.com/user-attachments/assets/b7b0e238-c622-4696-9c15-1707fe3e49a0" />
Vídeo com as animações: https://youtu.be/uq50LR4Y0YQ?si=j-Uc_a9Nu5nTThJr