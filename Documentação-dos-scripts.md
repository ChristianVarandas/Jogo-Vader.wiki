
# Explicações Gerais
## MétodosDoUnity

<ul>
<li><strong>Start()</strong> <br>
 É executado uma vez, quado o script é habilitado, antes do primeiro update; <br>
 Foi usado para atribuir valores a variáveis; <br>
</li>
<br>
<li><strong>Update()</strong><br>
 Executado uma vez a cada frame, variando com o FPS atual; <br>
 Nele, foram executadas condicionais que precisam ser verificadas o tempo todo e variáveis cujo valor muda frequentemente e deve ser atualizado; <br>
</li>

</ul>



# Scripts do Jogo
## Script dos menus
``` csharp
    public class Menu : MonoBehaviour
{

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
 <strong>Onclick();</strong> <br>
 Retorna um valor ou chama uma função quando o botão for clicado com o mouse. Não é usado no script, pois é uma funcionalidade feita no editor do Unity

 <strong>LoadScene();</strong> <br>
Possui o nome de uma cena como argumento e troca da cena atual para ela. Troca a cena para a cena do jogo nos botões "Reiniciar" e "Jogar" e para a cena do menu com o botão "Voltar".

<strong>Application.Quit;</strong> <br>
Fecha o jogo quando o botão "Sair" for clicado.<br>

## Script do jogador
``` csharp
public class Jogador : MonoBehaviour
{

    private CharacterController controleJogador;
    private Transform cam;
    float speed = 10;
    public int vida = 100;
    public Vector3 mover;

    void Start()
    {
        Cursor.lockState = CursorLockMode.Locked;
        Cursor.visible = false;
        controleJogador = GetComponent<CharacterController>();
        cam = Camera.main.transform;

        transform.position = new Vector3(280f, 0.43f, -253f);

    }

    void Update()
    {
        float horizontal = Input.GetAxis("Horizontal");
        float vertical = Input.GetAxis("Vertical");

        mover = new Vector3(horizontal, 0, vertical);

        mover = cam.TransformDirection(mover);
        mover.y = 0;

        controleJogador.Move(mover * Time.deltaTime * speed);

        if(mover != Vector3.zero)
        {
        transform.rotation = Quaternion.Slerp(transform.rotation, Quaternion.LookRotation(mover), Time.deltaTime * 10);
        }
       
        if(vida <= 0)
        {
            SceneManager.LoadScene("FimJogo");
            Cursor.lockState = CursorLockMode.None;
            Cursor.visible = true;
        }  
    }
}
```
### Variáveis
<ul>
<li>ControleJogador: Referência ao componente CharacterController do jogador, usado para colisões e movimento. </li>
<li>Cam: Recebe os valores do componente Transform da câmera, que guarda sua posição e rotação.</li>
<li>Velocidade: Número que define quão rápido o jogador vai se movimentar</li>
<li>Vida: Número que define quantos ataque o jogador pode sofrer antes de perder.</li>
<li>Mover: Vector3 que recebe a entrada do usuário para movê-lo.</li>
</ul>

<strong>Start()</strong><br>
<ul>
<li>Cursor.LockState; define se o cursor ficará trancado na tela ou não. O valor "CursorLockMode.Locked" deixa o cursor invisível e trancado no centro da tela, já que no jogo não há elementos que necessitam dele.</li>
<li>GetComponent<>(); busca por um componente do Unity no objeto que contém o script. Nesse caso, atribui o CharacterController do jogador à variável ControleJogador.</li>
<li>Camera.main.transform; Camera se refere a classe do Unity de mesmo nome que contém as câmeras da cena, main significa que a câmera buscada é a câmera principal, e transform retorna os valores do componente transform desse objeto. Ou seja, a variável Cam recebe o transform da câmera principal.</li>
<li>transform.position; muda os valores x, y e z do transform do objeto, alterando sua posição. Nesse script, leva o jogador para um posição no início do mapa.</li>
</ul>
<strong>Update()</strong>
<li>Floats horizontal e vertical; armazenam os valores de Input.GetAxis para mover o jogador nos eixos X e Z, seu valor é atribuído em Update para sempre se atualizar com a entrada do jogador.</li>
<li>Vector3 Mover; recebe os valores de horizontal e vertical em X e Z, respectivamente. O Y é sempre igual a 0 pois o jogo não tem movimento vertical. Logo depois também recebe um valor com o método TransformDirection para que a direção do objeto jogador se altere com a da câmera. Isso faz com que as direações do X e Z locais (do objeto jogador) mudem para que a frente sempre seja a direção da câmera. Finalmente, o valor Y é zerado para garantir que o jogador não se move verticalmente.</li>
<li>ControleJogador.Move(); Move é um método usado com o componente CharacterController para alterar sua posição com os valores de um Vector3. Aqui, a posição do jogador é alterada nos eixos X e Z quando as teclas de movimento são apertadas, com os valores de Input.GetAxis. Eles são multiplicados por Time.deltaTime, para que o movimento seja liso e não se altere com o FPS, e pelo valor da velocidade.</li>
<li>if(mover != Vector3.zero): o sinal de ! indica que a condição é invertida, então esssa condição será verdadeira quando o valor de mover seja diferente de (0,0,0), ou seja, quando o jogador se mover. Então, acontece algum movimento, o jogador é rotacionado. O método Quaternion.Slerp faz com que a rotação inicie na posição atual (tranform.position) e vá se aproximando da direção para qual a câmera está olhando (LookRotation(mover)). O último valor (Time.deltaTime * 10) define quão rápido essa rotação acontece.</li>
<li>if(vida <= 0 || transform.position.z >= -46); o sinal || signifaca que esxistem duas condições e a condicional será verdadeira se uma delas ou ambas, for verdadeira.<br>
Cada vez que o jogador sofre um ataque, o valor da sua vida diminui e quando ele chega a 0, o jogador perde e é enviado para o menu final. <br>
Alternativamente, quando o jogador passar da posição -46, significa que ele chegou no fim do mapa e ganhou, também sendo levado para a atela final.</li>
<br> 
