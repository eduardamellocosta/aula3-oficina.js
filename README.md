# aula3-oficina.js
jogo de perguntas
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jogo de perguntas</title>
</head>
<body>
    <h1>Quiz de Tecnologia!</h1>

    <p>Este quiz é relacionado ao tema tecnologia, você deverá responder algumas questões e logo verá sua pontuação</p>
    <p id="perguntas"> Clique iniciar</p>

    <button onclick="comecar()">Iniciar</button>

    <div id="botoes"></div>
    <h2 id="respostas"></h2>

    <script>
    let pontos = 0;
    function comecar(){
        document.getElementById("perguntas").innerHTML = "Questão 1. O que é Java Script?"

        document.getElementById("botoes").innerHTML = `
       <button onclick = "resposta1('A')"> É uma marca de tenis </button>
       <button onclick = "resposta1('B')"> Um computador </button>
       <button onclick = "resposta1('C')"> Uma linguagem de programação </button>`;
    }

    function resposta1(){
        if (opcao == 'C'){
            pontos++;
            alert("Parabéns, você acertou!");
        } else{
            alert("Que pena, você errou!");
        }
    }
    </script>
</body>
</html>
