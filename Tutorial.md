Bem vindo ao Tutorial do Editor Gráfico de Autômatos!

**1. O que é o Editor Gráfico de Autômatos?**

É um editor gráfico gratuito capaz de criar, editar e exportar autômatos finitos tanto determinísticos (AFD) quanto não determinísticos (AFND).
Exporte seu autômato para XML ou SVG.                                                                                                                     
Na imagem abaixo temos a tela principal do nosso editor.

![Tela inicial ](https://user-images.githubusercontent.com/60951272/129510908-15071d29-ac70-4d5a-9154-373ce43320e7.png)

**2. Conceitos Básicos**

   * **Aula**

Em autômatos, temos o círculo que é definido como o estado.

![telaInicial](https://user-images.githubusercontent.com/60951272/129511208-22bd235e-5c7e-4a5f-baf4-16b3bac00ba2.png)

> Ele representa o estado do autômato.                                                                                                                   
> É possível nomeá-lo clicando duas vezes dentro dele.                                                                                                   
> O seu tamanho pode ser modificado passando o mouse sobre o círculo de puxando sua borda.                                                               
> As cores do interior e da borda do estado podem ser modificadas.                                                                                      
> Você pode fazer uma captura de tela, indo em file e depois em print ou simplesmente pressionando CTRL + P.                                                   
> É possível inserir os estados ou seta no diagrama apenas clicando em seu símbolo.                                                                                    
> Clicar com o botão direito do mouse sobre um estado abrirá um menu com diversas opções.                                                                           

* **Autômato Finito Determinístico**

De maneira informal podemos dizer que o Autômato Finito Determinístico, também conhecido como AFD, é uma máquina computacional abstrata cuja capacidade de memorização consiste de um número finito e pré-definido de estados que ela pode assumir. Seu processamento consiste em decidir, dado um valor de entrada, como deverá proceder a mudança de estado da máquina.                                                                                                         
O processamento e os estados de um autômato finito podem ser expressados graficamente por um diagrama denominado diagrama de estados e demonstrado no exemplo a seguir.

![afd](https://user-images.githubusercontent.com/60951272/129511698-813748bb-14ef-4a3d-bfb8-524e774ebc9b.png)

* **Autômato Finito Não-Determinístico**

A diferença que temos do Autômato Finito Não-Determinístico para o Autômato Finito Determinístico é que no AFN é permitido mais de uma transição a partir do mesmo estado, para estados distintos, em consequência do mesmo evento. Uma palavra é aceita por um AFN se existe pelo menos um caminho alternativo, dentre todos os permitidos pelo autômato, que aceita essa palavra.                                                                                                    
Abaixo temos o exemplo de um AFN.

![afn](https://user-images.githubusercontent.com/60951272/129511709-beaebfdb-ae81-48cf-a4bd-b91a7775429b.png)

