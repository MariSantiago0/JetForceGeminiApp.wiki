# Explicação da tela

![imgnick1](https://github.com/MariSantiago0/JetForceGeminiApp/assets/128262640/6f66753c-c917-4d76-8f21-822dd3c27eb9)

Essa tela exibe uma imagem de fundo, uma imagem com o título e quatro botões navegáveis. A estrutura principal do código possui um "MainApp" que Define o tema e a tela inicial (TelaMenu), e a "TelaMenu" que usa um Stack para sobrepor a imagem de fundo com o conteúdo do menu.

## Componentes da Tela
Imagem de Fundo: Uma imagem carregada da pasta img que foi adicionada ao projeto.

Título: Imagem centralizada na parte superior.

Botões do Menu: São botões personalizado e organizados em uma coluna no centro da tela. Ele possui um texto dentro e uma cor de fundo com um efeito de "foregroundColor", que ao passar o mouse por cima ele da uma escurecida.

Cada botão tem a mesma personalização, mas navegam para uma tela diferente (His, Per, Pla, Gam).

```Dart
class TelaMenu extends StatelessWidget {
  const TelaMenu({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Stack(
        children: [
          // Adiciona a imagem de fundo
          Positioned.fill(
            child: Image.network(
              'img/fundo.jpeg', // Caminho para a imagem de fundo
              fit: BoxFit.cover, // Ajusta a imagem para cobrir toda a tela
            ),
          ),
          // Adiciona o conteúdo acima da imagem de fundo
          Center(
            child: Column(
              children: [
                const SizedBox(height: 30),
                Image.network(
                  'img/titulo.png',
                  width: 450,
                ),
                const SizedBox(height: 40),
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => His(),
                      ),
                    );
                  },
                  child: const Text("H I S T Ó R I A"),
                  style: ButtonStyle(
                    backgroundColor: MaterialStateProperty.all(Color(0xB3E2E2E2)), // 70% de transparência
                    foregroundColor: MaterialStateProperty.all(Color(0xFF000000)),
                    padding: MaterialStateProperty.all(const EdgeInsets.symmetric(vertical: 25)),
                    minimumSize: MaterialStateProperty.all(const Size(320, 0)),
                    shape: MaterialStateProperty.all(RoundedRectangleBorder(
                      borderRadius: BorderRadius.circular(50),
                    )),
                  ),
                ),
```

No código acima podemos obervar a estrutura com a imagem de fundo, titulo na parte superior da tela, e o código responsável por um dos botões (os outros são o mesmo mas com "Text" diferente").