# InvetoryMenuLib

## Pegando sua versão

### Maven

# **ATUALMENTE INDISPONÍVEL!**
Favor usar a jar no release ou faça faça download do repositório e instale-o no seu maven local.

```xml
<!-- Adiciona o repositório da Arantes para a build -->
<repositories>
        <repository>
                <id>arantes-repo</id>
                <url>https://mvn.arantes.dev/repository/maven-releases/</url>
        </repository>
</repositories>

<dependencies>
        <!-- Adiciona o InventoryMenuLib como dependência para a build -->
        <dependency>
            <groupId>dev.arantes</groupId>
            <artifactId>InventoryMenuLib</artifactId>
            <version>1.0</version>
        </dependency>
</dependencies>
```

### Dependência jar

Baixe uma versão [aqui](https://github.com/arantesxyz/InventoryMenuLib/releases).
Depois que você tiver a jar, coloque-a como dependência no seu projeto.


Você pode compilar ele dentro do seu plugin ou colocar o arquivo Jar direto na sua pasta plugins.

## Usage

Primeiramente, você precisa registrar os eventos. Faça:

```java
public void onEnable() {
        // ...

        new InventoryListener(this);

        // ...
}
```

### Menu paginado

O sistema de layout:

-   '#' = Conteúdo
-   '<' = Página anterior
-   '>' = Próxima página
-   'x' (ou qualquer outro char) = Borda

**A útlima linha deve ser ignorada quando for construir o layout, fazendo com que o mesmo tenha no máximo 5 linhas.**

```java
// Cria o menu com o nome e o layout
// {page} é substituído pelo número da página
PaginatedGUI gui = new PaginatedGUIBuilder(
                    "§8Menu | Página: {page}",
                    "xxxxxxxxx" +
                    "x#######x" +
                    "<#######>" +
                    "x#######x" +
                    "xxxxxxxxx"
            )

            // Define o material da borda e o nome
            // Você também pode definir ações caso queira que a borda seja clicável
            .setBorder(new ItemButton(Material.STAINED_GLASS_PANE, 1, "§eBorda", ""))

            // Coloca um item na 4ª posição da hotbar (última linha)
            .setHotbarButton(
                    (byte) 4,
                    new ItemButton(Material.COMPASS, 1, "§cFechar")
                        .addAction(ClickType.LEFT, (InventoryClickEvent e) ->
                                e.getWhoClicked().closeInventory())
            )

            // Define o item para o botão de próxima página
            .setNextPageItem(Material.ARROW, 1, "§6Próxima página")

            // Define o item para o botão de página anterior
            .setPreviousPageItem(Material.ARROW, 1, "§6Página anterior")

            // Coloca o conteúdo
            .setContent(
                    new ItemButton(Material.DIAMOND, 1, "Item"),
                    new ItemButton(Material.DIAMOND, 1, "Item"),
                    new ItemButton(Material.DIAMOND, 1, "Item"),
                    new ItemButton(Material.DIAMOND, 1, "Item")
            )

            // Constroi e retorna o PaginatedGUI
            .build();

// Mostra a primeira página para o jogador
gui.show(player);
```

### Menu único

```java
// Cria um menu passando o Titulo e o tamanho (3 * 9 -> 3 inventário de linhas)
final InventoryGUI gui = new InventoryGUI("Meu inventário", 3 * 9);

// Cria um botão
final ItemButton btn = new ItemButton(previousPageItem);

// Adiciona uma ação para um tipo específico de clique
btn.addAction(ClickType.RIGHT, (InventoryClickEvent e) -> {
        e.getWhoClicked().sendMessage("Você clicou com o botão direto to mouse!");
});

// Define a ação padrão
// A ação padrão será utilizada caso você não tenha registrado uma ação para
// a ação que o jogador executou
// Nesse exemplo, a gente registrou acima uma ação do tipo Clique direito, então se
// o usuário clicar de uma forma sem ser o clique direito a ação padrão será executada.
btn.setDefaultAction((InventoryClickEvent e) -> {
        e.getWhoClicked().sendMessage("Você clicou sem ser com o botão direito do mouse!");
});

// Coloc o botão no 5ª slot do inventário
gui.setButton(5, btn);

// Mostra o inventário pro jogador
gui.show(player);
```