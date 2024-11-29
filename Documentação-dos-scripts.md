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
</li> <br>

<li><strong>Input.GetAxis("Horizontal" e "Vertical); </li><br>
<li><strong>Input.GetMouseButtonDown()</strong> <br>
 // Ambos recebem um valor dependendo da tecla/botão apertado pelo usuário
 // GetAxis retorna um número, o valores "Horizontal e Vertical" retornam entre -1 e 1. Ao pressionar e soltar uma das teclas de movimento (W, A, S e D ou as setas, esse valor vai subindo de 0 até -1 para A, a seta esquerda, S e a seta para baixo; e de 0 a 1 para D, a seta direita, W e a seta para cima. <br>
 // GetMouseButtonDown retorna "true" quando um botão do mouse for pressionado ou apenas se for um botão específico, dependendo do valor entre parênteses, 0 para o botão esquerdo, 1 para o direito e 2 para o do meio.
</li>
<h2>}</h2>