# Bem vindo ao Wiki do PhanterMobileConstructor!
Para o perfeito funcionamento desta ferramenta é necessário (Além do web2py, pois ele é um plugin):

**importações python**
* psutil

OBS.: Outras importações são baterias incluídas no python e no web2py.


**programas instalados - Começar a desenvolver**
* nodejs (Juntamente com o npm)
* cordova (Instalado com o npm)
* phonepag-cli (Instalado com o npm)


**programas opcionais - Para compilar**
* Java SDK (compilar o apk)
 
## O que o plugin faz?

Pasta do web2py é criada uma pasta com o nome de cordova, nela inicialmente será instalada uma aplicação cordova padrão com o mesmo nome do aplicativo web2py. Para isso, com o plugin instalado, basta acessar a **página principal do plugin**: `http:\\seu_host_web2py:sua_porta\sua_aplicação\plugin_phantermobileconstructor\` que o processo dará início.
Se tudo der certo, a pasta cordova será criada, o servidor phonegap está rodando e você verá um aplicativo padrão rodando no web2py utilizando o html gerado no phonegap.

## Como desenvolver?

Se vc está familiarizado com o web2py, basta acessar o controller plugin_phantermobileconstructor.py, lá teremos 2 funções principais, a `css_head_layout_www` e a `www_index`, com suas respectivas views. Basta modificar os controllers e as views, a primeira com código CSS e a a segunda com HTML5, exatamente como é feito no desenvolvimento de aplicações Web2py. Sendo que o html gerado em www_index irá para o index.html da pasta www do cordova.
Para vizualizar o resultado, basta acessar: `http:\\seu_host_web2py:sua_porta\sua_aplicação\plugin_phantermobileconstructor\css_head_layout_www.css` (caso queira ver o css gerado) e `http:\\seu_host_web2py:sua_porta\sua_aplicação\plugin_phantermobileconstructor\www_index` (caso queira ver o html do index).
Ao final do desenvolvimento basta acessar a página principal do plugin e clicar em **compilar** que ele irá gerar o html que vai para o cordova e vc verá o resultado no servidor do phonegap.



