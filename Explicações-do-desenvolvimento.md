## Detalhamento do código e funções implementadas

## Criação do estado
<img width="461" alt="image" src="https://github.com/user-attachments/assets/7caecf08-4bd4-4802-95f1-c9b5dfefe3cf" />


Aqui é criado o estado que pode ser alterado, o StatefulWidget, depois ele é instanciado na classe _MovieListScreenState, que vai possuir todo o código carregamento e exibição dos filmes.


## Lista
<img width="421" alt="image" src="https://github.com/user-attachments/assets/91c697d4-faa4-4ec9-bc38-6d8053b80fdd" />


Cria a lista que futuramente vai armazenar todos os filmes. 


## Chama a função
<img width="162" alt="image" src="https://github.com/user-attachments/assets/0692a4dc-e86b-47db-bd87-a135e07eea64" />


Chama a função loadJson que vai carregar os dados do arquivo depois.


## Decodificação do arquivo
<img width="557" alt="image" src="https://github.com/user-attachments/assets/47deabc7-bc85-49c3-8090-afac1697b37f" />

Lê o arquivo, decodifica ele e atualiza o estado da classe _MovieListScreenState com os dados do arquivo


## Cards
<img width="514" alt="image" src="https://github.com/user-attachments/assets/403f717a-e8d2-4d3d-9948-ba20588b4f01" />

Aqui o código primeiro verifica se a lista esta vazia, se sim, ele mostra um ícone de carregamento, caso contrário, ele cria uma lista de cards onde cada um representa um filme. Dentro dos cards os atributos são exibidos por meio de um widget Text com templateString, juntando o texto fixo do nome do atributo com o valor dele, que é obtido a partir da lista criada anteriormente.