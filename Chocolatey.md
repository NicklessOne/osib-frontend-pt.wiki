Neste guia irei mostrar o passo a passo para instalar a ferramenta Chocolatey no sistema Windows. Esse gerenciador nos possibilita instalar dependências e ferramentas no sistema com poucos comandos e tudo pelo terminal. Iremos utilizá-la na instalação de várias ferramentas que iremos utilizar neste bootcamp. 

## Dependências

* Este tutorial não possui dependências.

## Instalando o Chocolatey

Para instalar o Chocolatey, você precisa do powershell. Para executá-lo, digite powershell no campo de busca do windows e, quando a opção "Windows Powershell" aparecer, clique com o botão direito sobre ele e selecione "Executar como administrador".

![](https://github.com/inkasadev/osib-frontend-pt/blob/main/assets/wiki/chocolatey/chocolatey_001.png?raw=true)

> Obs: Você pode executar o Powershell como administrador de outra forma, utilizando a tecla Windows + X ou clicando com o botão direito sobre o botão "Iniciar".

![](https://github.com/inkasadev/osib-frontend-pt/blob/main/assets/wiki/chocolatey/chocolatey_002.png?raw=true)

Execute o comando abaixo para verificar se você possui permissões para instalar dependências com o terminal:

`Get-ExecutionPolicy`

![](https://github.com/inkasadev/osib-frontend-pt/blob/main/assets/wiki/chocolatey/chocolatey_003.png?raw=true)

Caso o retorno desse comando seja "Restricted", execute o seguinte comando em seu terminal:

`Set-ExecutionPolicy AllSigned`

![](https://github.com/inkasadev/osib-frontend-pt/blob/main/assets/wiki/chocolatey/chocolatey_004.png?raw=true)

Quando aparecer a pergunta sobre "Alteração da Política de Execução", digite "S" e pressione "Enter".

![](https://github.com/inkasadev/osib-frontend-pt/blob/main/assets/wiki/chocolatey/chocolatey_005.png?raw=true)

Agora, execute o seguinte comando para instalar o Chocolatey:

`Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))`

![](https://github.com/inkasadev/osib-frontend-pt/blob/main/assets/wiki/chocolatey/chocolatey_006.png?raw=true)

Feito isso, teste se a instalação ocorreu corretamente executando o seguinte comando no seu terminal:

`choco`

> Obs: Talvez você tenha que fechar e abrir o seu terminal (com permissões de administrador!) novamente.

![](https://github.com/inkasadev/osib-frontend-pt/blob/main/assets/wiki/chocolatey/chocolatey_007.png?raw=true)

## Instalando o Chocolatey GUI

Para facilitar a interação com o Chocolatey, iremos utilizar um pacote chamado Chocolatey GUI, que nos dá uma interface visual para instalar, remover e atualizar pacotes. Execute o comando abaixo para instalar o Chocolatey GUI:

`choco install chocolateygui`

![](https://github.com/inkasadev/osib-frontend-pt/blob/main/assets/wiki/chocolatey/chocolatey_008.png?raw=true)

> Obs.: Caso apareça a pergunta “Do you want to run the script?([Y]es/[A]ll - yes to all/[N]o/[P]rint)”, digite “Y” e pressione “Enter”. Essa pergunta pode aparecer mais de uma vez.

![](https://github.com/inkasadev/osib-frontend-pt/blob/main/assets/wiki/chocolatey/chocolatey_009.png?raw=true)

Feito isso, abra o Menu Iniciar, verifique se o Chocolatey GUI está instalado e clique sobre ele.

![](https://github.com/inkasadev/osib-frontend-pt/blob/main/assets/wiki/chocolatey/chocolatey_010.png?raw=true)

Caso tudo tenha corrido bem, você deverá ter o Chocolatey GUI instalado no seu computador.

![](https://github.com/inkasadev/osib-frontend-pt/blob/main/assets/wiki/chocolatey/chocolatey_011.png?raw=true)