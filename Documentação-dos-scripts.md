using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Video;
using UnityEngine.SceneManagement;

## public class MetodosDoUnity : MonoBehaviour <br> {

<ul>
<li>Start() <br> { <br>
 É executado uma vez, quado o script é habilitado, antes do primeiro update; <br>
 Foi usado para atribuir valores a variáveis; <br>
} </li>

<li>Update() <br> { <br>
 Executado uma vez a cada frame, variando com o FPS atual; <br>
 Nele, foram executadas condicionais que precisam ser verificadas o tempo todo e variáveis cujo valor muda frequentemente e deve ser atualizado; <br>
} </li>
</li>
</ul>
<h2> } </h2>

## public class ClassesDoUnity : MonoBehaviour <br> {
<li>SceneManager.LoadScene() <br> { <br>
 Troca a cena atual do jogo para a cena cujo nome está entre parênteses; <br>
 No jogo, altera entre os menus de início e fim de jogo e o jogo em si; <br>
} </li>

<li>Application.Quit() <br> { <br>
 Fecha o jogo; <br>
} </li>

<li>GetComponent<>();

<br> <h2>}</h2>