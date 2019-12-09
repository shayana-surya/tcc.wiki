# Como baixar o código pela primeira vez:

Código disponível em: https://github.com/shayana-surya/tcc

## Passo 1) Instalar Git no seu computador:
### Windows: 
* Acesse o site oficial (https://gitforwindows.org/) e faça o download do instalador do GIT para Windows.
* Depois de baixado, clique duas vezes no arquivo para iniciar o assistente de instalação. Basta seguir as instruções na tela, clicando em Next. Ao término, clique em Finish para concluir com êxito a instalação.
* Abra o prompt de comando e digite os seguintes comandos no terminal: <p>
` git config --global user.name "Seu nome"` <p>
` git config --global user.email "exemplo@seuemail.com.br"` <p>

### Linux:
* Abra o prompt de comando e digite os seguintes comandos no terminal: <p>
`Sudo apt-get update ` <p>
`Sudo apt-get install git` <p>

* Verifique se a instalação ocorreu com sucesso usando `git --version`.
* Execute os seguintes comandos no terminal para configurar seu e-mail e nome de usuário que serão associados à sua conta GIT: <p>

` git config --global user.name "Seu nome"` <p>
` git config --global user.email "exemplo@seuemail.com.br"` <p>

## Passo 2) Clonar repositório no RStudio:

No RStudio, inicie um novo projeto: <p>
`New Project > Version Control > Git > Copia e cola URL do repositório > Create Project`. 

![](https://d33wubrfki0l68.cloudfront.net/b75f4f0ede543c7eb8c8af8060fecfeb2851a8e7/2cd7b/img/blog/rstudio-e-github/passo_2_criacao_do_rproj_pt2.gif)

Em "URL do repositório", cole o URL do repositório do TCC GitHub: https://github.com/shayana-surya/tcc

obs: Preste atenção aonde o projeto será salvo localmente.

