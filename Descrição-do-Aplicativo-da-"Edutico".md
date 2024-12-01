# Tela de Splash

![image](https://github.com/user-attachments/assets/069e3efa-f4ac-4f39-b4e8-6f9a947f6257)

Na tela de Splash adicionamos a logo da empresa e logo abaixo um LinearProgressIndicator que a partir do Timer adicionado depois de um determinado tempo é encaminhado para a tela principal.

```class _SplashScreenState extends State<SplashScreen> {
  @override
  void initState() {
    super.initState();
    // Espera 3 segundos antes de navegar para a tela principal
    Timer(const Duration(seconds: 7), () {
      Navigator.of(context).pushReplacement(MaterialPageRoute(
        builder: (context) => HomeScreen(),
      ));
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color(0xFFFFFEF8), 
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            Image.asset('assets/logoEdu.png'), 
            const SizedBox(height: 20), 
            SizedBox(
              width: 90,
              child: LinearProgressIndicator(
                valueColor: const AlwaysStoppedAnimation<Color>(Colors.blue), 
                backgroundColor: Colors.grey[300], // Cor de fundo da barra
              ),
            ),
          ],
    ),
  ),
  );
  }```

# Tela Principal

![image](https://github.com/user-attachments/assets/0198160b-0940-4c67-aa05-e32d725f14b4)


Logo ao abrir a tela inicial você consegue ver a logo da empresa, uma barra de pesquisa, os filtros por classificação indicativa e os cards dos produtos.
Todas as funcionalidades do app são utilizadas o sistema de Listas.
Para realizar os filtros de classificação indicativa foi necessário criar uma classe Produto para armazenar os dados dos produtos. A partir disso fizemos uma função para pegar somente o item "faixaEtaria" da lista produtos, onde se nenhuma faixa etária foi selecionada, exibe todos os produtos e se caso for selecionada inclui produtos com faixa etária maior ou igual à selecionada.

`class Produto {
  String img1;
  String img2;
  String img3;
  String nome;
  String preco; 
  String descri;
  int faixaEtaria;
  String precoAnt;
  String precoParc;
  String estoque;


  Produto({
    required this.img1,
    required this.img2,
    required this.img3,
    required this.nome,
    required this.preco,
    required this.descri,
    required this.faixaEtaria,
    required this.precoAnt,
    required this.precoParc,
    required this.estoque,
  });

}`


`// Variável para armazenar a faixa etária selecionada
  int? faixaEtariaSelecionada;

  // Função para filtrar os produtos pela faixa etária
  List<Produto> get produtosFiltrados {
    if (faixaEtariaSelecionada == null) {
      return produtos; // Se nenhuma faixa etária foi selecionada, exibe todos os produtos
    }
    //incluir produtos com faixa etária maior ou igual à selecionada
    return produtos.where((produto) => produto.faixaEtaria >= faixaEtariaSelecionada!).toList();
  }`

Alguns produtos que foram cadastrados:

`class _HomeScreenState extends State<HomeScreen> {
  List<Produto> produtos = [
    Produto(nome: 'Jogo de Tabuleiro - Banco Imobiliário - Estrela', preco: 'R\$ 169,99', img1: 'assets/prod1_1.jpg', img2: 'assets/prod1_2.jpg', img3: 'assets/prod1_3.jpg', descri: 'O sucesso do Banco Imobiliário agora com realidade aumentada! O jogador poderá interagir e ver seus imóveis se formando no tabuleiro para uma experiência ainda mais completa, com mais diversão nesse clássico jogo clássico da Estrela.', faixaEtaria: 10, precoAnt: 'R\$ 199,99', precoParc: '10x de R\$ 18,00', estoque: 'Em estoque'),
    Produto(nome: 'Carreta Pedagógica - Especial para bebês', preco: 'R\$ 95,90', img1: 'assets/prod2_1.jpg', img2: 'assets/prod2_2.jpg', img3: 'assets/prod2_3.jpg', descri: 'Além de ser divertido, é um brinquedo educativo, colorido, produzido em madeira e com peças geométricas de encaixe. Ótimo para o desenvolvimento da atenção, concentração, noções de movimento, coordenação motora, visual, cores, formas e raciocínio lógico das crianças. A Carreta é uma excelente opção de brinquedo para presentear. Contém: 1 carreta pedagógica - tamanho aproximadamente 49 cm de comprimento; 12 peças geométricas​; 1 proposta pedagógica escrita por pedagogas especialistas.', faixaEtaria: 1, precoAnt: 'R\$ 110,00', precoParc: '10x de R\$ 12,99', estoque: 'Indisponível'),
  ];`

Os cards dos produtos eles são compostos por uma imagem do produto, um texto do nome do produto e outro texto com o preço (sempre puxando os itens da lista). E ao clicar no card o usuário é encaminhado para a tela Detalhe Produto.

`@override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: () => Navigator.push(
        context,
        MaterialPageRoute(
          builder: (context) => DetalheProduto(produtos: produto),
        ),
      ),`

Imagem e textos
`child: Padding(
            padding: const EdgeInsets.all(8.0),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                ClipRRect(
                  borderRadius: BorderRadius.circular(15),
                  child: Image.asset(
                    produto.img1,
                    height: 150, 
                    width: double.infinity, 
                    fit: BoxFit.cover, 
                  ),
                ),
                const SizedBox(height: 10),
                Text(
                  produto.nome,
                  style: const TextStyle(
                    fontSize: 18,
                    fontFamily: 'Glacial Indifference Bold',
                  ),
                  maxLines: 1,
                  overflow: TextOverflow.ellipsis, // Garante que o texto não saia da área
                ),
                const SizedBox(height: 4),
                Text(
                  produto.preco,
                  style: const TextStyle(
                    fontWeight: FontWeight.bold,
                    color: Color(0xFF385BD2),
                    fontSize: 18,
                    fontFamily: 'Glacial Indifference Bold',
                  ),
                ),
              ],
            ),
          ),`

# Tela Detalhe Produto e Imagem em tela cheia 

![image](https://github.com/user-attachments/assets/8af1a2fc-bcd4-4486-9528-5db070e5e3ad)
![image](https://github.com/user-attachments/assets/e5481dc5-3291-488e-9d97-3e4e68ea1313)



Na tela Detalhe Produto é apresentado um carrossel com tres imagens do produto que foram inseridas na lista. Ao arrastar para o lado você tem acesso a todas, e ao clicar em cima de alguma imagem é possivel ver a imagem em tela cheia. 
Para obter este carrossel criamos uma classe especifica para isso, onde ela pega as imagens que foram adicionadas na lista e apresenta na tela. Para mudar a imagem do carrossel utilizamos o método dispose() que serve para liberar o controlador quando o widget for descartado. (obs: utilizamos a imagem em tela cheia como se fosse uma outra tela, entao ao clicar nela pequena o usuário é encaminhado para a tela imagem em tela cheia, e a partir de um botao ele pode retornar a tela detalhes de produto).

`class _CarrosselProdutoState extends State<CarrosselProduto> {
  int _currentPage = 0;
  final PageController _pageController = PageController();

  @override
  void dispose() {
    _pageController.dispose(); // Certifique-se de liberar o controlador quando o widget for descartado
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    // Aqui, utilizamos as imagens do produto passado como argumento
    List<String> images = [
      widget.produtos.img1,
      widget.produtos.img2,
      widget.produtos.img3,
    ]; `


`child: PageView.builder(
            controller: _pageController,
            itemCount: images.length,
            onPageChanged: (index) {
              setState(() {
                _currentPage = index;
              });
            },
            itemBuilder: (context, index) {
              return Padding(
                padding: const EdgeInsets.symmetric(horizontal: 10.0),
                child: ClipRRect(
                  borderRadius: BorderRadius.circular(20.0), 
                  child: GestureDetector(
                    onTap: () {
                      // Navegar para a tela de visualização em tela cheia
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => ImgCheia(imagem: images[index]),
                        ),
                      );
                    },`


E aqui está a classe que exibe a imagem

`class ImgCheia extends StatelessWidget {
  final String imagem;

  const ImgCheia({super.key, required this.imagem});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color(0xFFFFFEF8),
      appBar: AppBar(
        backgroundColor: Colors.transparent,
        elevation: 0,
        iconTheme: const IconThemeData(color: Colors.black),
      ),
      body: Center(
        child: Image.asset(
          imagem,
          fit: BoxFit.contain, 
        ),
      ),
    );
  }
}`

Logo abaixo da imagem há o preçoantigo e o novo maior, o preço parcelado e o estoque(Se está disponivel ou indisponivel). E abaixo do container dessas informações temos outro container com a descrição do produto.


#Tela de Pesquisa

![image](https://github.com/user-attachments/assets/feeb5df3-01f4-4116-9e55-45e3837941d5)
![image](https://github.com/user-attachments/assets/a08cbf14-7495-43ba-b972-5e756fc83d80)
![image](https://github.com/user-attachments/assets/14524347-ae34-49f4-a0a9-b23d5181cf20)

Ao clicar na barra de pesquisa da tela principal o usuário é encaminhado para uma tela de pesquisa, que assim que ele entra e nao digita nada na barra é mostrada a tela em branco com cataventos. Assim que ele começar a digitar a pesquisa já funciona apresentando os produtos ali presentes, se nao houver nenhum produto com o nome que o usuário digitou será mostrado uma mensagem de erro.

Na classe pesquisa, primeiro será nececessário utilizar uma lista filtrada, para o que o usuário irá digitar. Após terá o controlador do campo de pesquisa, e então terá a função que irá verificar se o campo não está vazio e vai filtrar os produtos. Verificando se o texto que foi digitado corresponde com o nome de algum produto, ignorando letras minusculas e maiusculas e criando uma nova listra que corresponda aos produtos filtrados. Após todos os produtos serão exibidos. E se caso a caixa de texto estiver vazia, nada será mostrado.

`class _PesquisaState extends State<Pesquisa> {
 
  List<Produto> produtosFiltrados = [];

  TextEditingController searchController = TextEditingController();

  // Função de pesquisa
  void filtroPesquisa(String query) {
    if (query.isNotEmpty) {
      List<Produto> dummyList = widget.produtos.where((produto) {
        return produto.nome.toLowerCase().contains(query.toLowerCase());
      }).toList();
      setState(() {
        produtosFiltrados = dummyList;
      });
    } else {
      setState(() {
        produtosFiltrados = [];
      });
    }
  }` 


Se não houver produtos correspondentes a pesquisa e a caixa de texto da pesquisa não estiver vazia apresentar uma mensagem que o produto não foi encontrado

`produtosFiltrados.isEmpty && searchController.text.isNotEmpty 
                ? const Center(
                    child: Column(
                      children: [
                        Icon(Icons.error_outline, size: 60, color: Colors.red),
                        SizedBox(height: 10),
                        Text(
                          'Nenhum produto encontrado.',
                          style: TextStyle(
                            fontSize: 18, 
                            color: Colors.red,
                            fontFamily: 'Glacial Indifference'),
                        ),
                      ],
                    ),
                  )`