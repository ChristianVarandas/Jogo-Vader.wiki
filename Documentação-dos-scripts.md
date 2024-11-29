using System; <br>
using System.Collections; <br>
using System.Collections.Generic; <br>
using UnityEngine; <br>
using UnityEngine.Video; <br> 
using UnityEngine.SceneManagement; <br>

## public class MetodosDoUnity : MonoBehaviour <br> {

<ul>
<li>Start() <br> { <br>
 É executado uma vez, quado o script é habilitado, antes do primeiro update; <br>
 Foi usado para atribuir valores a variáveis; <br>
} </li>
<br>
<li>Update() <br> { <br>
 Executado uma vez a cada frame, variando com o FPS atual; <br>
 Nele, foram executadas condicionais que precisam ser verificadas o tempo todo e variáveis cujo valor muda frequentemente e deve ser atualizado; <br>
} </li>
</li>
</ul>
<h2> } </h2>

## public class ClassesDoUnity : MonoBehaviour <br> {
<li><strong>SceneManager.LoadScene();</strong> <br>
 // Troca a cena atual do jogo para a cena cujo nome está entre parênteses <br>
 // No jogo, altera entre os menus de início e fim de jogo e o jogo em si <br>
</li><br>

<li><strong>Application.Quit();</strong> <br>
 // Fecha o jogo
</li><br>

<li><strong>GetComponent<>();</strong> <br>
 // Procura o componente nomeado entre <> no objeto que contém o script e retorna apenas um <br>
 // Usado no jogo para alterar e atributos como a posição de objetos

<h2>}</h2>