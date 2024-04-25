![image](https://github.com/IsabelaCSS/Dance-App/assets/128037357/c8d9a26f-d99b-4a51-b6c1-1b952dd04066)

Essa tela irá apresentar 3 escolhas para o usuário decidir qual modalidade, mostrando uma imagem representativa da modalidade e o nome, sendo as modalidades Hip Hop, Ballet e Jazz.
Logo abaixo da opções terá um rodapé com botões que irão indicar a navegação do usuário durante toda a aplicação.

### Widgets - Home
**1 - TextButton:** Ultilizado como botão com um texto.

**Parametro** 

    TextButton(
        style: TextButton.styleFrom(
          primary: Colors.blue,
          ),
          onPressed: () { },
          child: Text('TextButton'),
    )

--------------------------------------------------------------------------------------------------

**2 - Text:** Implementação de Texto.

**Parametro** 

    RichText(
      const TextSpan(text: 'texto'),)

--------------------------------------------------------------------------------------------------

**3 - IconButton:** Ultilizado como botão com imagem.

**Parametro** 
 
    IconButton(
          splashRadius: 100,
          iconSize: 200,
          icon: Ink.image(
            image: const NetworkImage(
                'https://picsum.photos/250?image=9'),
    ),