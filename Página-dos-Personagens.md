# Explicação da tela
![imgnick4](https://github.com/MariSantiago0/JetForceGeminiApp/assets/128262640/68ccd0b1-e4dd-49a1-b177-796cc91a9827)

Esta tela apresenta informações sobre três protagonistas principais do jogo "Jet Force Gemini".

# Componentes da tela

AppBar: Uma barra na parte superior da tela que exibe o título "Protagonistas" com fundo colorido.

Imagem de Fundo: Possui uma imagem de fundo carregada da pasta img que foi adicionada ao projeto.

Conteúdo: Uma lista de personagens com imagens e descrições personalizadas.

#### JUNO

Título: "JUNO" com fundo preto e bordas arredondadas.

Imagem: Centralizada com largura de 200.

Descrição: Texto sobre o Juno em um container com fundo semitransparente.

#### VELA

Título: "VELA" com fundo preto e bordas arredondadas.

Imagem: Centralizada com largura de 200.

Descrição: Texto sobre Vela em um container com fundo semitransparente.

#### LUPUS

Título: "LUPUS" com fundo preto e bordas arredondadas.

Imagem: Centralizada com largura de 200.

Descrição: Texto sobre Lupus em um container com fundo semitransparente.

```Dart
class Per extends StatelessWidget {
  const Per({Key? key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Protagonistas'),
        backgroundColor: Color(0xB31E314A),
      ),
      body: Stack(
        fit: StackFit.expand,
        children: [
          Positioned.fill(
            child: Image.network(
              'img/fundo.jpeg', // Caminho para a imagem de fundo
              fit: BoxFit.cover, // Ajusta a imagem para cobrir toda a tela
            ),
          ),
          SingleChildScrollView(
            child: Column(
              children: [
                const SizedBox(height: 40),
                Container(
                  padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8), // Adiciona padding ao texto
                  decoration: BoxDecoration(
                    color: Colors.black, // Cor de fundo preta
                    borderRadius: BorderRadius.circular(30), // Borda arredondada com raio de 30
                  ),
                  child: Text(
                    'JUNO',
                    style: TextStyle(
                      color: Colors.white, // Muda a cor do texto para branco
                      fontSize: 24, // Aumenta o tamanho da fonte
                      fontWeight: FontWeight.bold, // Deixa o texto em negrito
                    ),
                  ),
                ),
                const SizedBox(height: 10),
                Image.network(
                  'img/juno.png',
                  width: 200,
                ),
                const SizedBox(height: 15), // Adiciona um espaçamento pequeno abaixo da AppBar
                Padding(
                  padding: const EdgeInsets.symmetric(horizontal: 35), // Adiciona padding horizontal para espaçamento
                  child: Container(
                    padding: const EdgeInsets.all(20), // Padding interno do container do texto
                    decoration: BoxDecoration(
                      color: Color.fromRGBO(30, 49, 74, 0.7), // Cor de fundo do container do texto
                      borderRadius: BorderRadius.circular(10), // Borda arredondada
                    ),
                    child: Text(
                      'O líder corajoso e habilidoso da equipe Jet Force Gemini. Ele é determinado e leal aos seus companheiros, com habilidades excepcionais em combate.', // Texto do botão
                      textAlign: TextAlign.center, // Alinha o texto no centro
                      style: TextStyle(
                        fontSize: 17,
                        color: Color.fromARGB(255, 235, 235, 235), // Cor do texto
                      ),
                    ),
                  ),
                ),
```
Aqui só tem uma parte do código, mas que mostra a estrutura principal. Logo em seguida só foram utilizados os mesmos códigos para falar sobre os outros personagens.