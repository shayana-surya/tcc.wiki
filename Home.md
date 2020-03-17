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

# Baixando código atualizado e comitando novas atualizações 

![](https://d33wubrfki0l68.cloudfront.net/621bb60b7482ca33016b8b4e5be8ffecdcfb55cc/7fe95/img/blog/rstudio-e-github/fluxo_github_rstudio.png)
## Comando Pull
Este comando baixa o estado atual do projeto.Para continuar da onde outra pessoa que atualizou o código parou devemos dar um PULL, ou seja, puxar para a máquina o código mais atual que está no Github.

![](https://d33wubrfki0l68.cloudfront.net/750888079c2e5b7e9ddcba67fe86ee45a285a2cc/69cdd/img/blog/rstudio-e-github/passo_5_pull.gif)

OBSERVAÇÃO: **NUNCA** comece a alterar o código sem antes puxar(gitpull) a versão mais atual do código. Caso você altere sem puxar a versão atual poderá haver conflito nos arquivos.

## Comando Commit
Dar ‘commit’ é o que se faz quando você resolve aceitar as mudanças que você fez no seu código/projeto.

Salve as alterações feitas no seu projeto
Aperte em commit no R studio
Selecione os arquivos que deseja add ao commit
Confime a alteração apertando em Commit

![](https://d33wubrfki0l68.cloudfront.net/208eb10c08f175b373c01424d44c9ecb7e1fe3d5/bd608/img/blog/rstudio-e-github/passo_3_commit_1.gif)

## Comando Push

Depois de confirmar as alterações (e acreditar que elas estão prontas para serem enviadas para o repositório original), você pode usar o comando push.

![](https://d33wubrfki0l68.cloudfront.net/0d158bd25ca29a066cc9bef3967dc6243080f8c0/94113/img/blog/rstudio-e-github/passo_4_push.gif)


