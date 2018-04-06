# Instalação JDK - (Amb. Desenvolvimento)

## INTRODUÇÃO

Java é uma linguagem de programação orientada a objetos que utiliza os conceitos de maquina virtual (JVM) e bytecode para gerar códigos 100% portáveis, dado sua robustez e segurança entre outros vários atributos java conquistou o mercado e atualmente é a linguagem mais utilizada nas mais variadas aplicações

![](file:///C:/Users/NCC04-08/Desktop/Instala%C3%A7%C3%A3oJDKeNetBeans.png)

1º Passo - Escolhendo Downlaod JDK. [**Clique Aqui**](http://www.oracle.com/technetwork/pt/java/javase/downloads/index.html)

Você deverá escolher o Download igual o da Imagem.

![JDK-Download](https://user-images.githubusercontent.com/37197065/38397357-ac885aee-3913-11e8-966a-8391add1c3f0.png)

2º Passo - Escolhendo a versão.

Não esqueça de colocar na opção _**"Accept License Agreement"**_.

![Aceitar Licença](https://user-images.githubusercontent.com/37197065/38397459-1c36da3c-3914-11e8-991f-9e9cc10d06d6.png)


## Instalação

Para fazer a instalação, abra o executável como administrador e siga as instruções abaixo.

### 1º Passo - 
Apenas Next.

![Instalçao01](https://user-images.githubusercontent.com/37197059/38397797-150c2e4a-3916-11e8-86b3-4e8318fec129.png)

### 2º Passo - 
Então iram aparecer algumas features opcionais não iremos mexer em nenhuma delas pois queremos utilizar todos os recursos da ferramenta , clique em next:

![instalacao02](https://user-images.githubusercontent.com/37197059/38397801-15b781fa-3916-11e8-959e-9ef0a71da8ef.png)

### 3º Passo - 
Nesta parte da instalação e nos dada a opção de alterar o local da instalação por padrão sempre colocaremos em C:\Program Files\Java{versão do java este ultimo nível das pastas e geralmente o nome com o numero da versão que estará sendo instalada em sua máquina} (geralmente não precisamos setar este caminho ele e um caminho padrão) clique em próximo:

![instalacao03](https://user-images.githubusercontent.com/37197059/38397798-156df6d4-3916-11e8-837f-d9350859502f.png)

### 4º Passo -
 Nesta parte você precisara aguardar o carregamento, java pode levar uma relevante quantidade de tempo para ser instalado quando a instalação for finalizada com sucesso aparecera a tela da imagem abaixo você pode simplesmente fechar esta tela:

![instalacao04](https://user-images.githubusercontent.com/37197059/38397799-15954982-3916-11e8-808b-2ada9fda153d.png)



## Adicionando Java as variáveis de ambiente

Ao termino desta configuração de variáveis 'path' seremos capazes de chamar comandos Java de qualquer parte do nosso disco.

### 1º Passo - 

Clique em "configurações avançadas do sistema":

![S.O](https://user-images.githubusercontent.com/37197059/38397924-95ad95e8-3916-11e8-8285-b8f56e1103f7.png)

### 2º Passo - 

Na aba de avançado, clique em "`**Variáveis do Ambiente**`":
![S.O2](https://user-images.githubusercontent.com/37197059/38397923-9589d400-3916-11e8-9e05-cb4eba4527aa.png)

### 3º Passo - 

Ao abrir a tela, Clique em "**`Novo...`**":

![S.O3](https://user-images.githubusercontent.com/37197059/38397927-9617799a-3916-11e8-9ec4-a142eb96552f.png)
                    
Irá aparecer uma tela assim:

![S.O3.2](https://user-images.githubusercontent.com/37197059/38397926-95f65c10-3916-11e8-9241-a5b6f20c2de2.png)

Nesta tela: No campo "nome da variável" Iremos colocar "**JAVA_HOME**", no campo "valor da variável" você ira colocar o caminho da instalação do seu JDK (Obs: Geralmente o caminho da instalação será em C:\Program Files\Java{versão do java este ultimo nível das pastas e geralmente o nome com o numero da versão que estará sendo instalada em sua máquina}). Após nomeado a Variável e indicado o caminho aperte "**OK**".

### 4º Passo - 

Agora selecione a Variável `"Path"` e Clique em "**`Editar`**":

![S.O4](https://user-images.githubusercontent.com/37197059/38397935-97b46e3e-3916-11e8-88f1-8e3506f126d4.png)

## 5º Passo -

Percorra até o final do campo **Valor da Variável** e caso não haja um `  ;  ` Adicione o mesmo. E comece a digitar a partir dele: "**`%JAVA_HOME%\bin;%JAVA_HOME%\lib;`**"

![S.O5](https://user-images.githubusercontent.com/37197059/38397938-982eb856-3916-11e8-9cca-a597b2ed5b30.png)

Após feito este processo vá apertando "**OK**" nas telas, até que apareça a tela do Sistema Operacional novamente.


***


## Realizando testes


Vá no botão do Windows e na barra de pesquisa digite **cmd**, para abrir seu prompt de comando:

![Teste01](https://user-images.githubusercontent.com/37197059/38397976-d81450d4-3916-11e8-83e3-d635318dadc5.png)

Digite no CMD "javac - version" a seguinte mensagem devera ser exibida , " java version '{a versão do java que você instalou}' ".

![teste02](https://user-images.githubusercontent.com/37197059/38397979-d87ad174-3916-11e8-840d-fa16a721754c.png)

Passo: Digite no CMD "java -version" a seguinte mensagem devera ser exibida , "java version "a versão que você instalou" Java(TM) SE Runtime Environment (build a versão que você instalou) Java HotSpot(TM) Client VM (build 25.numero da release-b01, mixed mode, sharing)":




***
## Caso você tenha tido sucesso até aqui parabéns o java foi instalado com sucesso em sua máquina.
***



