using System; <br>
using System.Collections; <br>
using System.Collections.Generic; <br>
using UnityEngine; <br>
using UnityEngine.Video; <br> 
using UnityEngine.SceneManagement; <br>

## public class MetodosDoUnity : MonoBehaviour <br> {

<ul>
<li><strong>Start()</strong> <br> { <br>
 É executado uma vez, quado o script é habilitado, antes do primeiro update; <br>
 Foi usado para atribuir valores a variáveis; <br>
} </li>
<br>
<li><strong>Update()</strong> <br> { <br>
 Executado uma vez a cada frame, variando com o FPS atual; <br>
 Nele, foram executadas condicionais que precisam ser verificadas o tempo todo e variáveis cujo valor muda frequentemente e deve ser atualizado; <br>
} </li>
</li>
</ul>
<h2> } </h2>


# Scripts do Jogo

### public class Menu : MonoBehaviour
{ <br>
 //Script com métodos atribuídos aos eventos OnClick de cada botão dos menus de início e fim. 


 <strong>Onclick();</strong> <br>
 // Retorna um valor ou chama uma função quando o botão for clicado com o mouse <br>
 // Não é usado no script, pois é uma funcionalidade feita no editor do Unity

 <strong>LoadScene();</strong> <br>
 // Possui o nome de uma cena como argumento e troca da cena atual para ela

<strong>Application.Quit;</strong> <br>
 // Fecha o jogo


``` csharp
    public void IniciarJogo()
    {
        SceneManager.LoadScene("Jogo");
    }

    public void SairJogo()
    {
        Application.Quit();
    }

    public void Reiniciar()
    {
        SceneManager.LoadScene("Jogo");
    }

    public void Voltar()
    {
        SceneManager.LoadScene("Menu");
    }
}
```
// Os métodos IniciarJogo, Reiniciar e Voltar, são executados quando os botões com o mesmo texto são clicados, todos trocam a cena atual para as cenas do jogo no menu principal, do jogo no menu de derrota e do menu principal, respectivamente. <br>
// O método SairJogo fecha o jogo no menu principal.

### }

## 