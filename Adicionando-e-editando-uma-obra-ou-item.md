# Para adicionar uma nova obra ou novo item no catalogo obras do site basta:

1- acessar a pasta manutenção

2- acessar o item.js

## para adicionar um item:
1- vá ao final do código

2- adicione uma virgula no ultimo } do código

3- pressione entrer e insira o seguinte código:

    {
        id: 7, //Adicione um codigo pro produto que nao tenha sido utilizado
        categoria: "quadro", // selecione como categoria quadro, caneca ou outro.
        nome: "Boi", // adicione o nome do item
        descricao: "Representação do folclore catarinense.", // adicione a descrição do item
        tecnica: "Acrílica sobre tela", // adicione como foi feito o item
        tamanho: "50 x 70 cm", // adicione o tamanho do item
        valor: 950, // adicione o valor do item
        disponivel: true, // escreva true caso esteja disponível ou false caso nao esteja disponível
        imagem: "assets/110064784_p0.png" // coloque o caminho imagem do item
      }

## para editar um item
1- busque o item pelo id ou nome

2- ao encontrar para editar basta alterar de acordo com seu código da seguinte forma:

        id: 7, // altera o codigo pro produto
        categoria: "quadro", // Altera como categoria quadro, caneca ou outro.
        nome: "Boi", // Altera o nome do item
        descricao: "Representação do folclore catarinense.", // Altera a descrição do item
        tecnica: "Acrílica sobre tela", // Altera como foi feito o item
        tamanho: "50 x 70 cm", // Altera o tamanho do item
        valor: 950, // Altera o valor do item
        disponivel: true, // Altera true caso esteja disponível ou false caso nao esteja disponível
        imagem: "assets/110064784_p0.png" // Altera o caminho imagem do item