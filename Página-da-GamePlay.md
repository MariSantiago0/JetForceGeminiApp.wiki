# Explicação da tela
![imgnick3](https://github.com/MariSantiago0/JetForceGeminiApp/assets/128262640/fffc4592-c306-44d1-9c8b-b5440ae52879)

Uma tela simples que exibe várias imagens animadas (GIFs) relacionadas à jogabilidade do jogo.

## Componentes da tela
AppBar: Uma barra na parte superior da tela que exibe o título "Gameplay" com fundo colorido.

Imagem de Fundo: Ocupa toda a tela, carregada da pasta img que foi adicionada ao projeto.

GIFs de Gameplay: A tela é inteira composta por três GIFs centralizados e organizados em uma coluna, cada um com bordas arredondadas e espaçados verticalmente. Esses gifs estão dentro de "ClipRRect" que é frequentemente usado para aplicar bordas arredondadas a imagens.

```Dart
class Gam extends StatelessWidget {
  const Gam({Key? key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Gameplay'),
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
          Column(
            children: [
              const SizedBox(height: 20),
              ClipRRect(
                borderRadius: BorderRadius.circular(10),
                child: Image.network(
                  'img/game1.gif',
                  width: 250,
                ),
              ),
              const SizedBox(height: 20),
              ClipRRect(
                borderRadius: BorderRadius.circular(40),
                child: Image.network(
                  'img/game2.gif',
                  width: 250,
                ),
              ),
              const SizedBox(height: 20),
              ClipRRect(
                borderRadius: BorderRadius.circular(10),
                child: Image.network(
                  'img/game3.gif',
                  width: 250,
                ),
              ),
            ],
          ),
        ],
      ),
    );
  }
}
```
Todos os gifs possuem a mesma largura de 250.