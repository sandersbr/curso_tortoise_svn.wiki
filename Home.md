# Welcome to the curso_svn wiki!

![image](https://github.com/sandersbr/curso_tortoise_svn/assets/8373893/b837a741-b3b9-4ad4-a146-1b0a6860ea7f)

Este documento tem como objetivo orientar o básico necessário sobre a controle de versionamento com a ferramenta: TortoiseSVN

# Tópicos: 
* DOWNLOAD
  * MANUAL
  * INSTALADOR
* INSTALAÇÃO
* CONCEITO DE PROJETO E DE REPOSITORIO
* COMO CRIAR UM PROJETO
* COMO CRIAR UM REPOSITORIO
* ESTRUTURAR DIRETORIO DE PROJETOS DENTRO DO DIRETÓRIO DO REPOSITÓRIO

---
# DOWNLOAD

### DOWNLOAD - MANUAL

WEBSITE: https://tortoisesvn.net/support.html

LINK (Portuguese, Brazil, TortoiseSVN) PDF: https://sourceforge.net/projects/tortoisesvn/files/1.14.5/Documentation/TortoiseSVN-1.14.5-pt_BR.pdf/

LINK (Portuguese, Brazil, TortoiseSVN) HTML: https://tortoisesvn.net/docs/release/TortoiseSVN_pt_BR/index.html


### DOWNLOAD - INSTALADOR

Para realizar o download, sempre a melhor fonte é o site oficial ou proprietário da ferramenta. Fonte oficial: https://tortoisesvn.net/downloads.html
Utilizando o link acima você poderá baixar o arquivo TortoiseSVN-1.9.7.27907-x64-svn-1.9.7.msi ou sua versão superior. A depender apenas da data em que está fazendo o download.

![image](https://github.com/sandersbr/curso_tortoise_svn/assets/8373893/cb6cc07a-9b40-449e-bf2b-aa97d58090e6)


Como passar do tempo podem surgir novas versões do aplicativo e com isso algumas mudanças no leiaute e em funcionalidades. 
Por questão de didática você poderá realizar o download da versão utilizada neste tutorial no seguinte link: https://sourceforge.net/projects/tortoisesvn/
Utilizando o link acima você poderá baixar o arquivo TortoiseSVN-1.9.7.27907-x64-svn-1.9.7.msi ou qualquer outra versão disponível clicando na aba Files.

![image](https://github.com/sandersbr/curso_tortoise_svn/assets/8373893/5547fb4b-29b6-40aa-a066-919e04f35cb4)


![image](https://github.com/sandersbr/curso_tortoise_svn/assets/8373893/cc071907-5593-41e9-93eb-50f21eb61c98)

![image](https://github.com/sandersbr/curso_tortoise_svn/assets/8373893/ab3e58a7-9ac6-4f01-abf8-9c1a1bbd6bb1)


---
# INSTALAÇÃO

Localize o TortoiseSVN.exe

Execute o TortoiseSVN.exe

Será exibida a Janela Setup

tela 1: Welcome to the TortoiseSVN ... Setup Wizard

         [Next]

tela 2: License Agrrement

         (*) I accept the terms in the License Agreement

         [Next]

tela 3: Custom Setup

         Será criado diretoriório em C:\Arquivos de programas\TortoiseSVN

         Ou escolha outro caminho clicando em [Browse]

         [Next]

tela 4: Ready to Install

         [Install]

tela 5: Installing TortoiseSVN

         Status ...

         Aguarde 

         []

tela 6: Completing the TortoiseSVN ... Setup Wizard

         Click the Finish button to exit the Setup Wizard.

         [Finish]

tela 7: Installer Information

         You must restar your system for the configuration changes ade to TortoiseSVN to take effect.

         Você deve reiniciar seu sistema operacional para que as alterações de configuração feitas no TortoiseSVN tenham efeito.

         [Yes]

Em uma área vazia clique com o botão direito do mouse 

e veja se na caixa de contexto está sendo exibida as opções:

- SVN Checkout

- TortoiseSVN


---
# CONCEITO DE PROJETO E DE REPOSITÓRIO

--
# COMO CRIAR UM PROJETO
Neste momento vamos criar um diretório contendo um projeto de exemplo 
 
 crie uma pasta
 nomeie de projeto01
 abra a pasta
 crie um arquivo index.html contendo a estrutura básica do html

--
# COMO CRIAR UM REPOSITÓRIO
Neste momento vamos criar um diretório e definir como sendo um repositório

 crie uma pasta

 nomeie de repositório

 abra a pasta

 clique com o botão direito do mouse em uma área vazia de dentro da pasta

 será exibido o menu de contexto

 selecione: TortoiseSVN > Create repository here
 
 será exibida a janela: Repository created

 neste momento 

 The repository was successfully created.

 Do you want to create the default folder structure (trunk/branhes/tags) now?

 O repositório foi criado com sucesso. Deseja criar a estrutura de pastas padrão (tronco/ramos/etiqueta) agora?

 Dica: 

 se deseja controlar apenas 1 projeto ou deseja apenas estudar clique em [Create folder structure]

 se deseja controlar mais de 1 projeto ou apanhar nosso tutorial clique em [Start Repobrowser] 

---
# ESTRUTURAR DIRETORIO DE PROJETOS DENTRO DO DIRETÓRIO DO REPOSITÓRIO

Neste momento com a janela aberta do RepoBrowser, é exibida URL da pasta atual

clique com o botão direito do mouse na pasta exibida 

será exibido o menu de contexto exibindo 6 blocos

  01 -----

     Show log

     Export...

     Check out...

     Refresh

  02 -----

     Create folder...

     Add file...

     Add folder

  03 -----

     Add to Bookmarks

     Copy to clipboard > Urls

     Copy to clipboard > Filenames

     Copy to working copy...

     Copy to...

  04 -----

     Show properties

     Show revision properties

  05 -----

     Mark for comparison

  06 -----

     Update item to revision

     Create shortcut

...

A partir daqui vamos criar 3 pastas. Cada uma para armazenar diferentes projetos 

Então clique em "Create folder..."

será exibida janela "Create folder..."

no campo New name informe/digite Projeto01

pressione o botão [OK]



será exibida janela "Enter Log Message"

caso deseje, é opcional, deixar uma mensagem no log sobre o que está sendo feito neste momento. Exemplo: 

Foi criado diretório Projeto01

pressione o botão [OK]



O diretório foi criado e será exibido na parte direita da tela "Repository Browser"

Repita os passos anteriores para criar os diretórios Projeto02 e Projeto03



clique com o botão direito do mouse na pasta Projeto01 e repita os passos acima para criar a pasta trunk




 
 