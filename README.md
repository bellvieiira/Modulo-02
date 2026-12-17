Sistema de Gamers

Aplicação de terminal para gerenciar uma equipe de jogadores: cadastra, busca e remove jogadores, atualiza pontuações e calcula a média do time. Projeto desenvolvido no Módulo 02 do Programa Trilhas.

Menu do Sistema de Gamers no terminal

✨ Funcionalidades

O sistema funciona por um menu numérico, que se repete até a pessoa escolher sair:

Opção	O que faz
1 - Cadastrar jogador	Registra nome, função no time e pontuação (valida se a pontuação é um número).
2 - Deletar jogador	Remove um jogador pelo nome.
3 - Mostrar equipe	Lista todos os jogadores com função e pontuação.
4 - Média da equipe	Calcula a média de pontos por jogador.
5 - Buscar jogador	Procura um jogador pelo nome e mostra os dados dele.
6 - Atualizar pontos	Soma os pontos ganhos ao total de um jogador.
7 - Sair	Encerra o programa.

Quando a equipe está vazia, o sistema avisa em vez de dar erro.

🛠️ Tecnologias utilizadas
JavaScript: lógica do programa, com funções, vetores e objetos.
Node.js: execução no terminal.
prompt-sync: leitura do que a pessoa digita no terminal.
▶️ Como executar

É preciso ter o Node.js instalado.

Clone o repositório:
bash
git clone https://github.com/bellvieiira/Modulo-02.git
Entre na pasta do projeto:
bash
cd Modulo-02
Instale a dependência:
bash
npm install prompt-sync
Execute o programa:
bash
node index.js

Troque index.js pelo nome do seu arquivo, se for diferente.

ℹ️ Observação

Os jogadores ficam guardados apenas na memória enquanto o programa está aberto. Ao sair, os dados são perdidos.

👩‍💻 Autora

Isabelle Vieira

GitHub: @bellvieiira
LinkedIn: Isabelle Vieira
