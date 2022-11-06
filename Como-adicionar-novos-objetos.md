## Modelagem 3D - Blender

No Blender, modele o objeto normalmente, adicionando materiais para colorir. Ao encerrar, salve o arquivo e proceda:

1. **Selecione qualquer parte** do modelo para ser seu ponto principal, depois **pressione A** para selecionar tudo e então **CTRL+J / CMD+J** para unir todo o modelo em um objeto único.

| <img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/195923425-7603e2f2-0f10-4c25-825a-f6a3b567751e.png"> | <img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/195923517-188af555-5337-4e6a-982b-13b4cda54902.png"> | <img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/195923595-08314b53-b29a-4bf7-98d5-d1f3311df1a3.png"> |
| --- | --- | --- |
| Selecione uma parte | Aperte A | Aperte Ctrl/Cmd + J |

\
2. Com o modelo ainda selecionado, tenha certeza que o seu 3D Cursor está bem no ponto 0 central da cena. Vá em **Object > Set origin > Origin to 3D cursor**. Isso irá definir a origem do objeto na sua parte central inferior. Esse ponto de origem é o ponto utilizado para definir onde o modelo será posicionado na plataforma em relação ao chão, ou seja, essa etapa faz com que o modelo sempre apareça rente ao piso.

<img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/195923960-a35e0e46-7bfa-4928-b083-de85b92db1c8.png">

\
3. Após a união de todas as peças, é necessário garantir que todas as partes da mesh estão apontando para a direção correta. Para isso, selecione o objeto, **aperte a tecla TAB** e depois **aperte A** para selecionar todas as faces do modelo. Navegue no menu para **Mesh > Normals > Recalculate outside**

| <img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/195927238-e4cccdd2-c8d0-4ade-9ed6-d57b318b41bd.png"> | <img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/195927327-28f14f44-f8e9-452f-a0a9-4903f0a40770.png"> | <img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/195927372-3a20c262-0546-42ca-b357-5ec62b3e591c.png"> |
| --- | --- | --- |
| Pressione Tab | Aperte A | Mesh > Normals > Recalculate outside |

Após clicar em Recalculate outside pode parecer que nada ocorreu, mas a operação já está feita e concluída. **Aperte TAB** novamente para voltar para o modo anterior.

\
4. Vá para o menu **File > Export > .fbx**
<img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/195924979-38322c76-9891-4cc5-803f-eb37f57d2d4f.png">

\
5. Selecione a pasta onde quer salvar e nomeie o arquivo. **Selecione apenas a categoria "Mesh"** (seta 1) e depois **marque a caixa Apply Transform** (seta 2), essa caixa irá garantir que a orientação vertical do objeto no Blender seja a mesma quando for importado no Unity

![Group 1](https://user-images.githubusercontent.com/47862856/195926009-aa3fd182-6dba-4307-b0c2-1e966ac3aedb.png)

Caso o objeto continue aparecendo de lado no Unity mesmo marcando a caixa de Apply Transform, volte no Blender, selecione o modelo e aperte Ctrl/Cmd + A, para abrir o menu Apply, e selecione a opção All transforms.

\
Agora que o modelo já foi exportado corretamente, pode fechar o Blender. Preste atenção para **não** salvar o arquivo por cima da versão anterior, pois ele agora está como um modelo único, dificultando uma edição futura. Salve como cópia ou descarte essa versão. 

## Fazendo a foto do objeto - Blender

Para que os jogadores possam visualizar o objeto antes de selecioná-lo, é preciso que haja uma foto para o ilustrar. 
1. Abra o **arquivo "Estudio de Fotos"** no Blender. Esse arquivo já possui a câmera e iluminação configurados, não mexa em nenhum desses dois.

2. No menu **File > Import > FBX** selecione o arquivo .fbx do objeto que você acabou de exportar. Faça as rotações necessárias para que ele fique de frente para a câmera.
<img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/200175578-da5ffb78-68a5-4e79-b3d8-0331b940317a.png">

3. O objeto deve ficar em uma angulação de **45º no eixo Z** para obter a inclinação para a direita desejada. A posição do objeto na cena é livre, ele deve ser colocado de modo a ocupar o máximo de espaço possível da área capturada pela câmera.
<img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/200175730-095f510c-e730-4f6e-a87c-99b2c7ff981c.png">

4. Vá no menu **Render > Render Image**
<img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/200175830-eed88c3a-811f-4aa4-9f86-9389d60da350.png">

5. Agora vá em **Image > Save as**
<img width="398" alt="image" src="https://user-images.githubusercontent.com/47862856/200175886-7cd71de4-0151-427b-8724-d22409cf34b2.png">

6. Dê um nome para o arquivo e salve a imagem

## Adicionando a imagem no projeto - Unity

1. Abra a pasta "Img-objetos" dentro da pasta "Sprites"

2. Arraste o arquivo de imagem que você acabou de gerar para essa pasta
<img width="1440" alt="image" src="https://user-images.githubusercontent.com/47862856/200176018-a913cef1-70e8-4860-a0e6-8540171fd6ba.png">

3. No topo da tela em Texture Type selecione Sprite (2D and UI) e depois clique em Apply na parte inferior da lista.
![img config foto](https://user-images.githubusercontent.com/47862856/200176187-9d4cb38e-a5a0-4717-8df8-c8b61d548e10.png)

Pronto! A imagem está pronta para ser usada

## Configurando o objeto no jogo - Unity
Abra o projeto no Unity e vá para a pasta de modelos 3D.

1. Arraste o arquivo .fbx para a pasta de Modelos no Unity.
<img width="1440" alt="image" src="https://user-images.githubusercontent.com/47862856/195929093-ccdc5731-2226-4985-a3ee-0bd69ac34be1.png">

\
2. Na aba Model, **marque a caixa Read/Write** e depois **clique em Apply**. 
![Group 2](https://user-images.githubusercontent.com/47862856/195929559-70e0625f-49e9-4013-97fa-0692b37b3ae9.png)

\
3. Em Transform, clique nos 3 pontinhos e depois clique em Reset. Isso serve apenas para garantir que o objeto está na forma zerada e, se tudo nele estiver correto dessa maneira, estará certo também quando for usado dentro da plataforma.
![Group 3](https://user-images.githubusercontent.com/47862856/195930918-0047fb9f-86b4-4ba9-a6e1-5a4d12eb8ca8.png)

4. Agora, clique em Add component e adicione os seguintes componentes ao objeto:\
4.1 - Qualquer tipo de **collider**, **marcando a caixa Is Trigger**.\
4.2 - **Rigidbody**, **desmarcando a opção Use Gravity** e depois **marque a caixa Is Kinematic**.\
4.3 - O **script CheckPlacement**

| <img width="1497" alt="image" src="https://user-images.githubusercontent.com/47862856/195931645-34304070-ea90-46af-9c92-21db04bd88a0.png"> | <img width="1497" alt="image" src="https://user-images.githubusercontent.com/47862856/195931735-c2256f67-ca62-4c59-be83-164e6d9d2f88.png"> | <img width="1497" alt="image" src="https://user-images.githubusercontent.com/47862856/195932039-25375fab-7316-4d00-9b13-af8cd67f4191.png"> |
| --- | --- | --- |
| Mesh Collider | Rigidbody | Script CheckPlacement |

\
5. No campo de Tag, no topo da tela, selecione a tag Objetos.
![Group 4](https://user-images.githubusercontent.com/47862856/195932554-4e6eb467-2554-424e-8611-2649aff23234.png)

\
6. Agora abra a pasta de prefabs do seu projeto e, com o objeto já configurado, arraste-o para a pasta. Selecione Original Prefab no pop-up que irá aparecer
<img width="1360" alt="image" src="https://user-images.githubusercontent.com/47862856/195932997-c170e402-9f67-4151-9b6e-ca9f394f1c9b.png">

\
7. Nomeie o prefab de forma correta, incluindo letra maiúscula e acentos onde necessário. O nome do arquivo do prefab é o nome que será exibido ao jogador, então é importante que ele faça sentido e esteja gramaticalmente correto
<img width="1497" alt="image" src="https://user-images.githubusercontent.com/47862856/195933231-e2f630d6-27b9-415a-a898-b650a020a186.png">

Pronto! O prefab já está salvo e corretamente configurado. Você já pode deletar o objeto original da hierarquia da cena e ficar apenas com o prefab.

## Adicionando o objeto na lista - Unity

Agora que o prefab já está configurado corretamente, é hora de torná-lo acessível para o jogador.

1. Vá para a pasta **Dados dos objetos** e clique com o botão direito. Selecione **Create > Dados do objeto**. Nomeie o arquivo com o nome do objeto que está sendo adicionado
<img width="1440" alt="image" src="https://user-images.githubusercontent.com/47862856/200174775-44421ba1-d246-4d61-90a0-c03c50fd53f0.png">

2. Preencha todos os campos de informação do arquivo, arrastando o prefab para o campo "Prefab" e o sprite para "Imagem do objeto"
<img width="351" alt="image" src="https://user-images.githubusercontent.com/47862856/200176768-fff8e384-683e-4e03-b4cc-bc177d1bfb70.png">

3. Agora, na hierarquia, abra o objeto Canvas - Paineis > Objetos > Scroll > Grid Add Objetos
<img width="321" alt="image" src="https://user-images.githubusercontent.com/47862856/200176867-0dbe571a-6a88-48f0-afa3-6e6c8d6d6e43.png">

4. Arraste o arquivo de dados para a Lista Todos os Dados. Posicione ela em ordem alfabética
<img width="1440" alt="image" src="https://user-images.githubusercontent.com/47862856/200176888-63cb6ddf-1d46-44c8-a36b-df4aec8c7378.png">

Pronto! Agora ao dar play o objeto já está aparecendo no menu e pode ser utilizado pelos usuários dentro da plataforma.