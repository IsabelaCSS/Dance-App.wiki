![image](https://github.com/IsabelaCSS/Dance-App/assets/128037357/1b831d87-90a7-4545-9a2f-1b73269e9e9e)

Essa tela irá apresentar uma foto do grupo junto,o nome e um botão de favoritos, logo abaixo o nome do lider/gerente, história e turmas disponiveis do grupo. Também será implementado um mapa para a vizualização do endereço para o usuário, um botão de matricular que direcionará para o site de inscrição do grupo, comentários e avaliações do google sobre o local.

### Widgets - Telas do grupo.  
**1 - Container:** Ultilizado para pintar uma parte especifica na tela.

**Parametro** 

    Container(
        color: Colors.black,
        child: Text('Container'),
    );

--------------------------------------------------------------------------------------------------

**2 - Image:** É a implementação de uma imagem.

**Parametro** 

    const Image(
      image: NetworkImage('https://flutter.github.io/assets-for-api-docs/assets/widgets/owl.jpg'),
    )

--------------------------------------------------------------------------------------------------

**3 - Text:** Implementação de Texto.

**Parametro** 

    RichText(
      const TextSpan(text: 'texto'),)

--------------------------------------------------------------------------------------------------

**4 - TextButton:** Ultilizado como botão com um texto.

**Parametro** 

    TextButton(
        style: TextButton.styleFrom(
          primary: Colors.blue,
          ),
          onPressed: () { },
          child: Text('TextButton'),
    )

--------------------------------------------------------------------------------------------------

**5 - IconButton:** Ultilizado como botão com imagem.

**Parametro -** 

    IconButton(
          splashRadius: 100,
          iconSize: 200,
          icon: Ink.image(
            image: const NetworkImage(
                'https://picsum.photos/250?image=9'),
          ),
          
--------------------------------------------------------------------------------------------------

**6 - FlutterMap:** Ultilizado para mapa do google.

**Parametro -** 

        Widget build(BuildContext context) {
          return FlutterMap(
            options: MapOptions(
              initialCenter: LatLng(51.509364, -0.128928),
                 initialZoom: 9.2,
        ),
        children: [
          TileLayer(
            urlTemplate: 'https://tile.openstreetmap.org/{z}/{x}/{y}.png',
            userAgentPackageName: 'com.example.app',
          ),
          RichAttributionWidget(
            attributions: [
              TextSourceAttribution(
                'OpenStreetMap contributors',
                onTap: () => launchUrl(Uri.parse('https://openstreetmap.org/copyright')),
              ),
            ],
          ),
        ],
      );
    }
    
--------------------------------------------------------------------------------------------------

*7 - Scrollbar:** Ultilizado para rolagem de tela.
**Parametro -** 

        Scrollbar(
         child: listView.builder(
             itemCount: 20,
             itemBuilder:(c, i) => MyItem(i).
            ),
        )