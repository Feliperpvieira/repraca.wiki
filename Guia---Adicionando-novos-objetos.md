## Modelagem 3D

No Blender, modele o objeto normalmente, adicionando materiais para colorir. Ao encerrar, salve o arquivo e proceda:

1. Selecione qualquer objeto para ser seu ponto principal, depois pressione A para selecionar tudo e então CTRL+J / CMD+J para unir todo o modelo em um objeto único.

| <img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/195923425-7603e2f2-0f10-4c25-825a-f6a3b567751e.png"> | <img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/195923517-188af555-5337-4e6a-982b-13b4cda54902.png"> | <img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/195923595-08314b53-b29a-4bf7-98d5-d1f3311df1a3.png"> |
| --- | --- | --- |
| Selecione uma parte | Aperte A | Aperte Ctrl/Cmd + J |

2. Com o modelo ainda selecionado, tenha certeza que o seu 3D Cursor está bem no ponto 0 central da cena. Vá em Object > Set origin > Origin to 3D cursor. Isso irá definir a origem do objeto na sua parte central inferior. Esse ponto de origem é o ponto utilizado para definir onde o modelo será posicionado na plataforma em relação ao chão, ou seja, essa etapa faz com que o modelo sempre apareça rente ao piso.

<img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/195923960-a35e0e46-7bfa-4928-b083-de85b92db1c8.png">

3. Vá para o menu File > Export > .FBX
<img width="1495" alt="image" src="https://user-images.githubusercontent.com/47862856/195924979-38322c76-9891-4cc5-803f-eb37f57d2d4f.png">

4. Selecione a pasta onde quer salvar e nomeie o arquivo. Selecione apenas a categoria "Mesh" (seta 1) e depois marque a caixa Apply Transform (seta 2), essa caixa irá garantir que a orientação vertical do objeto no Blender seja a mesma quando for importado no Unity

![Group 1](https://user-images.githubusercontent.com/47862856/195926009-aa3fd182-6dba-4307-b0c2-1e966ac3aedb.png)