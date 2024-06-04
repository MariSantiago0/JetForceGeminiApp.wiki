# Explicação da tela
![imgnick5](https://github.com/MariSantiago0/JetForceGeminiApp/assets/128262640/8352ae3f-b77a-42d5-903b-a3c68452c30e)

Esta tela apresenta informações sobre diferentes planetas do jogo "Jet Force Gemini".

## Componentes da tela

AppBar: Uma barra na parte superior com um titulo e uma cor de fundo. No inicio da barra, possui uma seta responsável por voltar à tela de Menu.

Imagem de Fundo: Possui uma imagem de fundo carregada da pasta img que foi adicionada ao projeto.

Conteúdo: Uma lista de planetas com imagens e descrições personalizadas e organizadas em containers.

#### GOLDWOOD

Título: "GOLDWOOD" com fundo preto e bordas arredondadas.

Descrição: Texto sobre Goldwood em um container com fundo semitransparente.

#### S.S. ANUBIS

Título: "S.S. ANUBIS" com fundo preto e bordas arredondadas.

Descrição: Texto sobre a S.S. Anubis em um container com fundo semitransparente.

#### TAWFRET

Título: "TAWFRET" com fundo preto e bordas arredondadas.

Descrição: Texto sobre Tawfret em um container com fundo semitransparente.

#### SEKHMET

Título: "SEKHMET" com fundo preto e bordas arredondadas.

Descrição: Texto sobre Sekhmet em um container com fundo semitransparente.

#### CERBERUS

Título: "CERBERUS" com fundo preto e bordas arredondadas.

Descrição: Texto sobre Cerberus em um container com fundo semitransparente.

```Dart
class Pla extends StatelessWidget {
  const Pla({Key? key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Planetas'),
        backgroundColor: Color(0xB31E314A),
      ),
      body: Stack(
        fit: StackFit.expand,
        children: [
          Positioned.fill(
            child: Image.network(
              'img/fundo.jpeg', // Caminho para a imagem de plano de fundo
              fit: BoxFit.cover, // Ajusta a imagem para cobrir toda a tela
            ),
          ),
          SingleChildScrollView(
            child: Column(
              children: [
                Center(
                  child: Image.network(
                    'img/planetas.jpg', // Caminho para a imagem no topo
                    width: 300,
                  ),
                ),
                SizedBox(height: 30),
                Container(
                padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8), // Adiciona padding ao texto
                decoration: BoxDecoration(
                  color: Colors.black, // Cor de fundo preta
                  borderRadius: BorderRadius.circular(30), // Borda arredondada com raio de 30
                ),
                
                child: Text(
                  'GOLDWOOD',
                  style: TextStyle(
                    color: Colors.white, // Muda a cor do texto para branco
                    fontSize: 24, // Aumenta o tamanho da fonte
                    fontWeight: FontWeight.bold, // Deixa o texto em negrito
                  ),
                ),
              ),
              SizedBox(height: 10),
              Padding(
                  padding: const EdgeInsets.symmetric(horizontal: 35), // Adiciona padding horizontal para espaçamento
                  child: Container(
                    padding: const EdgeInsets.all(20), // Padding interno do container do texto
                    decoration: BoxDecoration(
                      color: Color.fromRGBO(30, 49, 74, 0.7), // Cor de fundo do container do texto
                      borderRadius: BorderRadius.circular(10), // Borda arredondada
                    ),
                    child: Text(
                      'Goldwood é o primeiro planeta que os jogadores visitam. É uma floresta exuberante, cheia de vida vegetal e animal. No entanto, Goldwood está sob ataque das hordas de Drones, uma raça hostil que ameaça a paz do planeta.', // Texto do botão
                      textAlign: TextAlign.center, // Alinha o texto no centro
                      style: TextStyle(
                        fontSize: 17,
                        color: Color.fromARGB(255, 235, 235, 235), // Cor do texto
                      ),
                    ),
                  ),
                ),
```
Esse é só uma parte do código, mas que mostra a estrutura da imagem de fundo e os textos utilizados para explicar sobre cada planeta.