Desenvolvido por Murilo Bezerra

***

# Procedural Mesh

A geração procedural do terreno e dos objetos é feito através do componente Procedural Mesh que pode ser anexado à um ator, com esse componente é possível criar e manipular as Mesh e vértices de um ator. O ator pode possuir mais de uma mesh, isso é denominada section e podem ser acessada por seu índice.

# Create Mesh Section

Cria ou reescreve uma seção de mesh em um ator, essa função possui os seguintes parâmetros:

- Target : referência do Procedural Mesh componente em que será aplicada a função.

- Section Index: inteiro que representa o índice da seção que deverá ser criada ou reescrevida.

- Vertices : é um array de vectors que representa a posição das vértices da mesh. Por exemplo, para fazer um quadrado pode se usar o array { [0,0,0] , [0,1,0] , [1,1,0] , [1,0,0] }.

- Triangle : é um array de inteiros que indica o caminho de vértices que deve ser seguido(formando as arestas) para formar os triângulos, os elementos desse array devem ser múltiplos de 3. Seguindo no exemplo do quadrado, o array dos triângulos pode ser { 0 , 1 , 2 , 3 , 2 , 1 }, os inteiros representam os índices das vértices que serão ligados, então a vértice 0 ([0,0,0]) se conecta com a 1 ([0,1,0]) e depois com a 2 ([1,1,0]) e por fim com a 0 novamente, formando um triângulo. O mesmo acontece com outro triângulo, 3, conectando-se com 2, conectando-se com 1, conectando-se com 3 novamente. A união desses dois triângulos forma uma mesh em forma de quadrado.

- Normals : array opcional de normal vector para cada vértice, se for preenchido deve conter o mesmo número de elementos do array Vertices. Normals podem ser calculadas automaticamente com a função Calculate Tangemts for Mesh.

- UV0 ... UV3 : array opcional de vector 2D que representa as coordenadas de textura para cada vértice, deve ter o mesmo número de elementos do array Vertices.

- Vertex Color : array opcional de cores lineares que representa a cor de cada vértice, deve conter o mesmo número de elementos do array Vertices. 

- Tangents : array opcional da estrutura Proc Mesh Tangent que indica a tangente de cada vértice, deve ter o mesmo número de elementos do array Vertices. Assim como o Normals, a Tangents pode ser calculada automaticamente pela função Calculate Tangemts for Mesh .

- Create Collision: bool que indicará se a mesh section deverá ter colisão, essa opção adiciona um considerável custo em processamento.


