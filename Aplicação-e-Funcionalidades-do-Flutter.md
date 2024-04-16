## Tópicos
- (1)Container
- (2)Text
- (3)Image
- (4)ListView
- (5)AppBar
- (6)Button
- (7)Row e Column
- (8)Icon
- (9)BottomNavigationBar


## Funcionalidades do Flutter
### 1. **Container**
É um widget conveniente que combina widgets comuns de pintura, posicionamento e dimensionamento. Os principais parâmetros são:
 - `child`: Está dentro do container e pode conter qualquer widget do Flutter, como um **Text**, **Image**, **Column**, **Row**, etc.
 - `alignment`: Serve para alinhar o child dentro do Container. Ele recebe um valor do tipo Alignment. Um exemplo é o **Alignment.center** que centraliza o child dentro do Container.
 - `padding`:  É usado para dar um espaço interno ao Container. Ele recebe um valor do tipo **EdgeInsets**. Por exemplo, **EdgeInsets.all(8.0)** irá adicionar um padding de 8 pixels em todas as direções (topo, direita, fundo, esquerda).
 - `decoration`: É usado para decorar o Container. Ele recebe um valor do tipo **BoxDecoration**, que pode incluir configurações como **cor de fundo**, **bordas**, **sombras**, **gradientes**, etc.
 - `constraints`: Define restrições de tamanho para o Container. Ele recebe um valor do tipo **BoxConstraints**, que pode definir o **minWidth**, **maxWidth**, **minHeight**, **maxHeight**, etc.
 - `margin`:  Da um espaço externo ao Container. Ele recebe um valor do tipo **EdgeInsets**. Por exemplo, **EdgeInsets.all(8.0)** irá adicionar uma margem de 8 pixels em todas as direções (topo, direita, fundo, esquerda).

<br>

### 2. **Text**
Exibe uma string de texto com um único estilo. Os principais parâmetros são:
 - `data`: O texto que será exibido. Ele recebe um valor do tipo **String**.
 - `style`: Estiliza o texto. Ele recebe um valor do tipo **TextStyle**, que pode incluir configurações como **cor do texto**, **tamanho da fonte**, **peso da fonte**, **estilo da fonte**, etc.
 - `textAlign`: Alinha o texto. Ele recebe um valor do tipo **TextAlign**. Por exemplo, **TextAlign.center** irá centralizar o texto.
 - `textDirection`: Define a direção do texto. Ele recebe um valor do tipo **TextDirection**. Por exemplo, **TextDirection.rtl (right to left)** irá fazer o texto fluir da direita para a esquerda.
 - `locale`: Localiza o texto. Ele recebe um valor do tipo **Locale**. Por exemplo, **Locale('pt', 'BR')** irá localizar o texto para o português do Brasil.
 - `softWrap`: Controla se o texto deve quebrar em várias linhas. Ele recebe um valor do tipo **bool**. Por exemplo, **softWrap: true** irá fazer o texto quebrar em várias linhas se ele for muito longo para caber na linha.
 - `overflow`: Controla como o texto deve ser exibido quando ele ultrapassa o espaço disponível. Ele recebe um valor do tipo **TextOverflow**. Por exemplo, **overflow: TextOverflow.ellipsis** irá fazer o texto ser cortado e exibir ‘…’ se ele for muito longo para caber no espaço disponível.
 - `textScaleFactor`: Escalar o texto. Ele recebe um valor do tipo **double**. Por exemplo, **textScaleFactor: 1.5** irá fazer o texto ser 50% maior do que o tamanho normal.
 - `maxLines`: Definir o número máximo de linhas que o texto pode ocupar. Ele recebe um valor do tipo **int**. Por exemplo, **maxLines: 3** irá fazer o texto ocupar no máximo 3 linhas.

<br>

### 3. **Image**
Exibe uma imagem. Os principais parâmetros são:
 - `image`: Exibe a imagem. Ele recebe um valor do tipo **ImageProvider**, que pode ser um **AssetImage, NetworkImage, FileImage, etc.**
 - `frameBuilder`: Este parâmetro é uma função que permite personalizar a construção do quadro da imagem. Ele recebe um valor do tipo **ImageFrameBuilder.**
 - `errorBuilder`: Permite definir um widget a ser exibido no caso de erro ao carregar a imagem. Ele recebe um valor do tipo **ImageErrorWidgetBuilder**.
 - `semanticLabel`: Fornece uma descrição textual da imagem para acessibilidade. Ele recebe um valor do tipo **String**.
 - `excludeFromSemantics`: Exclui a imagem da árvore de semântica, que é usada para acessibilidade. Ele recebe um valor do tipo **bool**.
 - `centerSlice`: Define a parte da imagem que deve ser esticada para preencher o espaço. Ele recebe um valor do tipo **Rect**.
 - `matchTextDirection`: Fazer a imagem seguir a direção do texto. Ele recebe um valor do tipo **bool**.
 - `gaplessPlayback`: Controla se a imagem deve piscar entre quadros. Ele recebe um valor do tipo **bool**.
 - `isAntiAlias`: Controla se a imagem deve ser suavizada. Ele recebe um valor do tipo **bool**.

<br>

### 4. **ListView**
Uma lista rolável de widgets organizados linearmente. Os principais parâmetros são:
 - `scrollDirection`: Define a direção de rolagem. Ele recebe um valor do tipo **Axis**. Por exemplo, **Axis.vertical** fará a lista rolar verticalmente.
 - `reverse: Define se a lista deve ser exibida em ordem reversa. Ele recebe um valor do tipo **bool**. Por exemplo, **reverse: true** fará a lista começar do final.
 - `controller`: Controla a posição de rolagem da lista. Ele recebe um valor do tipo **ScrollController**.
 - `primary`: Determina se a lista é a principal de rolagem na página. Ele recebe um valor do tipo **bool**.
 - `physics`: Define como a lista responde à interação do usuário. Ele recebe um valor do tipo **ScrollPhysics**.
 - `shrinkWrap`: Define se a extensão da lista no eixo de rolagem deve ser determinada pelo conteúdo da lista. Ele recebe um valor do tipo **bool**.
 - `itemExtent`: Este parâmetro é usado para forçar os filhos a terem a extensão do item no eixo de rolagem. Ele recebe um valor do tipo **double**.
 - `addAutomaticKeepAlives`: Determina se os descendentes devem ser envolvidos automaticamente com **AutomaticKeepAlive**. Ele recebe um valor do tipo **bool**.
 - `addRepaintBoundaries`: Determina se os descendentes devem ser envolvidos automaticamente com RepaintBoundary. Ele recebe um valor do tipo bool.
 - `addSemanticIndexes`: Determina se os descendentes devem ser associados a índices semânticos. Ele recebe um valor do tipo **bool**.
 - `cacheExtent`: Define quantos pixels de rolagem devem ser mantidos no cache para rolagem mais rápida. Ele recebe um valor do tipo **double**.
 - `children`: Define os widgets filhos que serão exibidos na lista. Ele recebe uma lista de **widgets**.
 - `semanticChildCount`: Anuncia quantos filhos semânticos podem ser alcançados. Ele recebe um valor do tipo **int**.
 - `dragStartBehavior`: Determinar o comportamento do início do arrasto. Ele recebe um valor do tipo **DragStartBehavior**.

<br>

### 5. **AppBar**
Uma barra de aplicativos (conhecida como app bar) consiste em uma barra de ferramentas e potencialmente outros widgets, como TabBar e FlexibleSpaceBar. Os principais parâmetros são:
 - `leading`: Este é o widget que é exibido antes do título. Geralmente é um ícone de menu ou de voltar.
 - `automaticallyImplyLeading`: Este é um booleano que define se o AppBar deve inferir automaticamente o widget Leading. Se for verdadeiro e o leading for nulo, o AppBar deduz um widget adequado com base na rota atual.
 - `title`: Este é o widget principal do AppBar. Geralmente é um texto que descreve a funcionalidade da página atual.
 - `actions`: Este é uma lista de widgets que são exibidos após o título. Geralmente são ícones de ações como pesquisa, configurações, etc.
 - `flexibleSpace`: Este é um widget que é empilhado atrás do toolbar e a barra inferior. Pode ser útil para criar efeitos de deslocamento.
 - `bottom`:  Este é um widget que aparece na parte inferior do AppBar.
 - `elevation`: Este é um double que define a elevação do AppBar. Isso controla a sombra abaixo do AppBar.
 - `shadowColor`: A cor da sombra abaixo do AppBar.
 - `shape`: Define a forma do AppBar.
 - `backgroundColor`: A cor de fundo do AppBar.
 - `brightness`: Este é um enum que define a luminosidade do AppBar. Pode ser Brightness.dark ou Brightness.light.
 - `iconTheme`:  Este é um tema que define a aparência dos ícones no AppBar.
 - `actionsIconTheme`: Este é um tema que define a aparência dos ícones na lista de ações.
 - `textTheme`: Este é um tema que define a aparência do texto no AppBar.
 - `primary`:  Se for verdadeiro, este AppBar será exibido no topo da tela.
 - `centerTitle`: Se for verdadeiro, o título será centralizado.
 - `titleSpacing`: Este é um double que define o espaçamento ao redor do título.
 - `toolbarOpacity`: Este é um double que define a opacidade da barra de ferramentas.
 - `bottomOpacity`: Este é um double que define a opacidade da parte inferior do AppBar.
 - `toolbarHeight`: Este é um double que define a altura da barra de ferramentas.

<br>

### 6. **Button**
Um botão é um widget que o usuário pode tocar para interagir. Flutter tem vários tipos de botões como ***`ElevatedButton`, `TextButton`, `OutlinedButton`, etc.*** Os principais parâmetros são:
 - `onPressed`: Esta é a função que será chamada quando o botão for pressionado. Se essa função for nula, o botão será desativado.
 - `onLongPress`: Esta é a função que será chamada quando o botão for pressionado por um longo período. Se essa função for nula, o botão não responderá ao pressionamento longo.
 - `style`: Este é um objeto ButtonStyle que define a aparência do botão. Você pode definir várias propriedades como cor de fundo, elevação, forma, etc.
 - `focusNode`: Este é um objeto FocusNode. Quando o botão tem o foco, ele aceita as ações do teclado.
 - `autofocus`: Este é um booleano que define se o botão deve ser focado automaticamente quando é criado.
 - `clipBehavior`: Este é um enum Clip que define como o botão deve ser recortado. Pode ser ***Clip.none, Clip.hardEdge, Clip.antiAlias, ou Clip.antiAliasWithSaveLayer.***
 - `child`: Este é o widget que é exibido dentro do botão. Geralmente é um widget Text ou Icon.

<br>

### 7. **Row** e **Column**
São widgets flexíveis para organizar outros widgets verticalmente e horizontalmente. Os principais parâmetros são:
 - `mainAxisAlignment`: Define o alinhamento dos filhos ao longo do eixo principal. Para um Row, o eixo principal é horizontal e para um Column, é vertical.
 - `mainAxisSize`: Este é um enum que define o tamanho do espaço ao longo do eixo principal ocupado pelo widget. Pode ser MainAxisSize.min (ocupar o mínimo de espaço possível) ou MainAxisSize.max (ocupar o máximo de espaço possível).
 - `crossAxisAlignment`: Este é um enum que define o alinhamento dos filhos ao longo do eixo transversal. Para um Row, o eixo transversal é vertical e para um Column, é horizontal.
 - `verticalDirection`:  Este é um enum que define a direção do eixo vertical. Pode ser VerticalDirection.up (os widgets são posicionados de baixo para cima) ou VerticalDirection.down (os widgets são posicionados de cima para baixo).
 - `textDirection`: Este é um enum que define a direção do texto. Pode ser TextDirection.rtl (direita para esquerda) ou TextDirection.ltr (esquerda para direita).
 - `textBaseline`:  Este é um enum que define a linha de base usada para alinhar o texto.
 - `children`: Esta é uma lista de widgets que são os filhos do widget Row ou Column.

<br>

### 8. **Icon**
Um ícone gráfico. Os principais parâmetros são:
 - `semanticLabel`: Este é um texto que descreve o ícone. É usado para acessibilidade (leitura em voz alta para usuários com deficiência visual).
 - `textDirection`: Este é um enum que define a direção do ícone. Pode ser TextDirection.rtl (direita para esquerda) ou TextDirection.ltr (esquerda para direita). Isso é especialmente importante para ícones que têm uma direção, como setas ou ícones de texto.

<br>

### 9. **BottomNavigationBar**
É uma barra localizada no canto inferior da página que exibe as telas disponíveis para navegação. Os principais parâmetros são:
 - `items`: É uma lista de itens de navegação inferior. Cada item é um BottomNavigationBarItem que tem um ícone e título.
 - `onTap`:  É uma função de retorno de chamada que é acionada quando um item é tocado. O índice do item tocado é passado para essa função.
 - `currentIndex`: É o índice do item atualmente selecionado na barra de navegação inferior.
 - `elevation`: Define a elevação da barra de navegação inferior. A elevação controla a sombra abaixo da barra de navegação.
 - `type`: Define o layout da barra de navegação inferior. Pode ser fixed (padrão) ou shifting.
 - `fixedColor`: Define a cor dos itens quando BottomNavigationBarType.fixed é selecionado.
 - `backgroundColor`: Define a cor de fundo da barra de navegação inferior.
 - `iconSize`: Define o tamanho dos ícones dos itens.
 - `selectedItemColor`: Define a cor do item selecionado.
 - `unselectedItemColor`: Define a cor dos itens não selecionados.
 - `selectedFontSize`:  Define o tamanho da fonte do título do item selecionado.
 - `unselectedFontSize`: Define o tamanho da fonte do título do item não selecionado.
 - `selectedLabelStyle`: Define o estilo do título do item selecionado.
 - `unselectedLabelStyle`: Define o estilo do título do item não selecionado.
 - `showSelectedLabels`: Define se os rótulos do item selecionado devem ser mostrados ou não.
 - `showUnselectedLabels`:  Define se os rótulos do item não selecionado devem ser mostrados ou não.
 - `mouseCursor`: Define o cursor do mouse quando um item é passado por cima.

