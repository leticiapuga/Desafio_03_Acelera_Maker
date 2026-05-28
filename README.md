PROJETO COBOL - CÁLCULO DE SALÁRIO FINAL

Este projeto foi desenvolvido como uma atividade prática para aplicar conceitos básicos da linguagem COBOL, principalmente o uso de parágrafos, PERFORM e organização modular do código.

O programa recebe os dados de um funcionário, calcula o bônus de acordo com o tempo de empresa e exibe o salário final já com o valor do bônus aplicado.

------------------------------------------------------------
SOBRE O FUNCIONAMENTO
------------------------------------------------------------

O programa solicita as seguintes informações:

- Nome do funcionário;
- Salário base;
- Tempo de empresa em anos.

Com base no tempo de empresa, o bônus é calculado da seguinte forma:

- Até 1 ano: 5% de bônus;
- De 2 a 5 anos: 10% de bônus;
- Acima de 5 anos: 15% de bônus.

Ao final, o programa exibe:

- Nome do funcionário;
- Salário base;
- Percentual de bônus aplicado;
- Valor do bônus;
- Salário final.

------------------------------------------------------------
ARQUIVOS DO PROJETO
------------------------------------------------------------

1. salario_funcionario.cbl

Esta é a versão principal do programa, seguindo a estrutura obrigatória solicitada no enunciado.

Ela utiliza os seguintes parágrafos:

- MAIN-PROCEDURE
- ENTRADA-DADOS
- CALCULA-BONUS
- CALCULA-SALARIO
- EXIBE-RESULTADO

A execução dos parágrafos é feita com PERFORM, deixando o código mais organizado e fácil de entender.

2. salario_funcionario_com_menu.cbl

Esta é uma versão extra do programa.

Além de calcular o salário final, ela possui um menu interativo com as opções:

1 - Calcular salário final
2 - Sair

Essa versão também utiliza PERFORM UNTIL para repetir o programa enquanto o usuário desejar continuar, além de possuir o parágrafo VALIDA-DADOS.

------------------------------------------------------------
COMO RODAR O PROJETO
------------------------------------------------------------

Para executar o projeto, é necessário ter o GnuCOBOL instalado no computador.

No Windows, abra o terminal na pasta onde estão os arquivos do projeto.

Exemplo:

C:\COBOL\projeto_cobol_salario

------------------------------------------------------------
RODANDO A VERSÃO PRINCIPAL
------------------------------------------------------------

Para compilar o programa principal, use o comando:

cobc -x -free salario_funcionario.cbl -o salario_funcionario.exe

Depois, execute com:

.\salario_funcionario.exe

------------------------------------------------------------
RODANDO A VERSÃO COM MENU
------------------------------------------------------------

Para compilar a versão com menu, use o comando:

cobc -x -free salario_funcionario_com_menu.cbl -o salario_menu.exe

Depois, execute com:

.\salario_menu.exe

Ao abrir o programa com menu, escolha uma das opções:

1 - Calcular salário final
2 - Sair


