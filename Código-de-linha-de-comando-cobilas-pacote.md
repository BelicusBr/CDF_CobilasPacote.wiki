## Descrição
O projeto e um estudo bem simples e besta para reunir vários arquivos num só arquivo que faz o papel de um pacote.


## Linhas de comando
1. help/ajuda => mostra uma lista de comandos
2. exit/sair => sair do cmd
3. clear/limpar => limpar a tela do cmd
4. cmd => inicializa uma linha de comando
5. cmd init pack : {nome do pack} => inicia um novo pacote
6. cmd init entry : {caminho do arquivo} : {caminho relativo} => inicia uma nova entrada
7. cmd focus pack : {nome do pack}/{índice} => foca no pacote para ser manipulado
8. cmd show pack => mostra o pacote que está focado
9. cmd show packs => mostra os pacotes que estão registrados
10. cmd show entries => mostra as entradas que estão alocadas no pacote que está focado
11. cmd delete pack : {nome do pack}/{índice} => deletar o pacote
12. cmd delete entry : {caminho relativo}/{índice} => deleta a entrada do pacote que está focado
13. cmd rename pack : {nome do pack} : {novo nome do pack} => renomeá um pacote
14. cmd rename entry : {caminho do arquivo} : {caminho relativo} => renomeá uma entrada do pacote que está focado
15. cmd in pack : {caminho do arquivo pack} => deserializa um arquivo de pacote
16. cmd in entry changeContent : {caminho do arquivo} : {caminho relativo} => modifica o conteúdo da entrada de um pacote que está focado
17. cmd out pack : {nome do pack} : {caminho do arquivo pack} => serializa um pacote num arquivo de pacote
18. cmd out entry : {caminho relativo} : {caminho do diretório de saída} => serializa a entrada num diretório especificado
19. cmd out info : {caminho do arquivo de saída} => gera uma saída com informações em .xml
