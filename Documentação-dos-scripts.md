
# Explicações Gerais
## Métodos do Unity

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
    void Start()
    {
        Cursor.lockState = CursorLockMode.None;
        Cursor.visible = true;
    }
    public void IniciarJogo()
    {
        SceneManager.LoadScene("Jogo");
    }

    public void SairJogo()
    {
        Application.Quit();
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
    float Velocidade = 12;
    public int vida = 100;
    public Vector3 mover;
    public Slider moverSlider;
    

    // Start is called before the first frame update
    void Start()
    {
        Cursor.lockState = CursorLockMode.Locked;

        controleJogador = GetComponent<CharacterController>();
        cam = Camera.main.transform;

        transform.position = new Vector3(280f, 0.43f, -253f);

        moverSlider.maxValue = 100;
        moverSlider.minValue = 0;
    }

    // Update is called once per frame
    void Update()
    {
        float horizontal = Input.GetAxis("Horizontal");
        float vertical = Input.GetAxis("Vertical");



        mover = new Vector3(horizontal, 0, vertical);

        mover = cam.TransformDirection(mover);
        mover.y = 0;

        controleJogador.Move(mover * Time.deltaTime * Velocidade);

        if (mover != Vector3.zero)
        {
            transform.rotation = Quaternion.Slerp(transform.rotation, Quaternion.LookRotation(mover), Time.deltaTime * 10);
        }

        if (vida <= 0 || transform.position.z >= -46)
        {
            SceneManager.LoadScene("FimJogo");
        }
        
            moverSlider.value = vida;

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
<li>MoverSlider: referência ao componente slider que controla a barra de vida.</li>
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
<li>moverSlider.max/minValue: define os valores máximo e mínimo da barra de vida como a vida máxima e mínima.</li>
<li>moverSlider.value = vida: define o comprimento da barra de vida (que é igual ao valor do slider) com o valor da vida do jogador. </li>


## Script dos inimigos

``` csharp
public class InimigoAtacando : MonoBehaviour
{
    [SerializeField] float alcance = 20f;
    [SerializeField] float velocidadeOlhar = 5f;

    public Jogador JogadorScript;
    public int dano;
    private Transform jogadorTransform;
    private float espera = 0f;
    private float esperaTempo = 3f;

    public AudioClip ataqueTiro;
    public AudioClip carregarAtaque;
    AudioSource tocarSom;

    void Start()
    {
        tocarSom = GetComponent<AudioSource>();
        jogadorTransform = GameObject.Find("Jogador").transform;
    }
    

    void Update()
    {
       
        Vector3 posicaoJogador = new Vector3(jogadorTransform.position.x, transform.position.y, jogadorTransform.position.z); 



        if (Vector3.Distance(transform.position, posicaoJogador) < alcance) // QUando o jogador estiver dentro do alcance
        {
            //tudo isso é pro inimigo se virar pro jogador
            Vector3 direcaoJogador = posicaoJogador - transform.position;
            float virar = velocidadeOlhar * Time.deltaTime;
            Vector3 virarPara = Vector3.RotateTowards(transform.forward, direcaoJogador, virar, 0f);

            transform.rotation = Quaternion.LookRotation(virarPara);

            if (espera <= 0.1)
            {
                tocarSom.PlayOneShot(carregarAtaque);
            }
            espera += Time.deltaTime; //conta o tempo que passou
            Debug.Log(espera);
            if (espera >= esperaTempo) // após X segundos reseta o contador e faz o ataque
            {
                espera = espera - esperaTempo;

                inimigoAtacar();
            }
        }

    }
    public void inimigoAtacar()
    {
        //Cria um raycast mirado no jogador
        RaycastHit ataque;
        if (Physics.Raycast(new Vector3(transform.position.x, transform.position.y + 1f, transform.position.z), transform.forward, out ataque, alcance))
        {
            Debug.Log(ataque.collider);
            tocarSom.PlayOneShot(ataqueTiro);
            if (ataque.collider.gameObject.tag == "Player")
            {
                JogadorScript.vida -= dano;
            }
        }
    }

}
```
### Variáveis
<ul>
<li>Alcance; distância máxima entre o inimigo e jogador para que o inimigo ataque.</li>
<li>VelocidadeOlhar; o quão rápido o inimigo vai se virar para a posição do jogador./li>
<li>JogadorScript; referência ao script que controla o jogador para acessar sua variável "vida".</li>
<li>Dano; número que será subtraído da vida do jogador quando ele é acertado.</li>
<li>JogadorTransform; referência ao componente Transform do jogador para usar sua posição.</li>
<li>Espera; usada como um contador para o tempo entre os ataques.</li>
<li>EsperaTempo; valor que o inimigo espera antes de atacar.</li>
<li>tocarSom: referência ao componente AudioSource, que reproduz arquivos de áudio. </li>
<li>AudioClip(s): referências à arquivos de som</li>
</ul>

<strong>Start()</strong><br>
<ul>
<li>GameObject.Find; procura um GameObject pelo seu nome, com o .transform, retorna os valores do transform do objeto encontrado.</li>
</ul>

<strong>Update()</strong><br>
<ul>
<li>PosicaoJogador; é criado um Vector3 que armazena a posição do jogador nos eixos X, Y e Z.</li>
<li>Vector3.Distance; retorna a distância entre dois vetores como um float.</li>
<li>if (Vector3.Distance(transform.position, posicaoJogador) < alcance); checa se o jogador está dentro do alcance do ataque do inimigo. Enquanto ele estiver, os códigos seguintes serão executados:</li>
 <ul>
<li>distanciaJogador; subtrai-se os valores das posições do jogador e inimigo para ter a posição do jogador em relação ao inimigo</li>
<li>virar; a velocidade com que o inimigo se vira é multiplicada com Time.Deltatime para que não se altere com o FPS.</li>
<li>RotateTowards(transform.forward, direcaoJogador, virar, 0f); transform.forward é a rotação do objeto no eixo Z, ou seja, a direção para qual ele está virado. O método RotateTowards retorna esse valor rotacionado para direçãoJogador, dentro da velocidade definida em virar. Esses valores são atribuídos a virarPara</li>
<li>Quaternion.LookRotation(virarPara); faz com que a frente do objeto seja rotacionada para a direção de virarPara. O quaternion é o que o Unity usa pra realizar rotações.</li>
<li>espera += Time.deltaTime; quando o jogador entra no alcance, o ataque é carregado. Essa soma aumenta o valor do contador com o tempo.</li>
<li>if (espera >= esperaTempo); quando passa tempo suficiente para o ataque ser realizado, o contador volta pro 0 e o método inimigoAtacar é chamado.</li>
<li> if (espera <= 0.1): quando o contador de tempo estiver no zero e o inimigo esperando para atacar;  </li>
<li>PlayOneShot, reproduz um arquivo de som uma vez. No caso acima, toca o som de carregamento da arma e depois, o de tiro.</li>
</li>
</ul>
</ul>

<strong>inimigoAtacar()</strong> <br>
<ul>
<li>RaycastHit; armazena informações sobre um Raycast, que é um raio invisível.</li>
<li>if (Physics.Raycast(transform.position, transform.forward, out ataque, alcance)); Physics.Raycast, cria um raio partindo da posição do inimigo, indo na direção para qual o inimigo está virado. Seu comprimento é igual ao alcance e informações sobre ele são armazenadas em ataque.</li>
<li>Ao invés apenas transform.position do inimigo, foi criado outro Vector3 simplesmente para fazer o raio sair do torso, e não dos pés do inimgo, pois quando ele sia dos pés, a colisão com o CharacterController não acontecia corretamente.</li>
<li>if (ataque.collider.gameObject.tag == "Player"); se o raio colidir com o jogador, o valor de dano é subtraído da sua vida.</li>
</ul>

## Script que controla as portas que separam o jogo em 3 fases
``` csharp
public class Fase : MonoBehaviour
{

    public static int inimigosDerrotados;
    public int totalInimigos;
    Animator animarPorta;

    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        abrirPorta();
    }

    void abrirPorta()
    {
        if (inimigosDerrotados > totalInimigos)
        {
            animarPorta = GetComponent<Animator>();
            animarPorta.SetTrigger("PortaAberta");

        }
    }
}
```

### Variáveis
<ul>
<li>inimigosDerrotados; é estático pois deve ser igual para todas as porta, conta quatos inimigos o jogador derrotou.</li>
<li>totalInimgos; diferente para cada porta, é a quantidade de inimigos que devem ser derrotados para que ela abra.</li>
</ul>

### Métodos
<strong>Update(): </strong>
Chama o método AbrirPorta quando o número de inimigos derrotados alcançar o total da fase atual.

<strong>AbrirPorta: </strong>
Chama uma animação que abre a porta, permitindo que o jogador siga para a próxima parte.

## AtaqueJogador
``` csharp
public class AtaqueJogador : MonoBehaviour
{
    public Jogador scriptJogador;
    public GameObject sabre;
    public bool ataquePronto = true;
    public float velocidadeAtaque = 3f;
    public AudioClip somSabreAtaque;
    public bool atacando = false;
    public Fase fase;
    BoxCollider colisor;

    private void Start()
    {
        colisor = GetComponent<BoxCollider>();
        colisor.enabled = false;
    }
    void Update()
    {
        if (Input.GetMouseButtonDown(0) && ataquePronto)
        {
                ataque();
        }
    }
    public void ataque()
    {
        atacando = true;
        colisor.enabled = true;
        ataquePronto = false;
        Animator animacao = sabre.GetComponent<Animator>();
        animacao.SetTrigger("Ataque");

        AudioSource somSabre = GetComponent<AudioSource>();
        somSabre.PlayOneShot(somSabreAtaque);

        StartCoroutine(tempoAtaque());
    }

    IEnumerator tempoAtaque()
    {
        StartCoroutine(colisaoAtaque());
        yield return new WaitForSeconds(velocidadeAtaque);
        ataquePronto = true;
    }

  IEnumerator colisaoAtaque()
    {
        yield return new WaitForSeconds(1f);
        atacando = false;
        colisor.enabled = false;
    }

    public void OnTriggerStay(Collider other)
    {
        if(other.tag == "Inimigo" && atacando)
        {
            Destroy(other.gameObject);
            Fase.inimigosDerrotados += 1;
        }
        
    }
}

```

### Variáveis
<ul>
<li>scriptJogador; referência ao script que controla o jogador para alterar suas variáveis.</li>
<li>sabre; referência ao objeto do sabre de luz para animação.</li>
<li>ataquePronto; booleano que verifica se o jogador pode atacar.</li>
<li>velocidadeAtaque; tempo mínimo entre cada ataque.</li>
<li>somSabreAtaque; Arquivo de Aúdio para o ataque.</li>
<li>atacando; booleano que informa se o ataque está sendo executado.</li>
<li>fase;  referência ao script das portas para alterar suas variáveis.</li>
</ul>

### Métodos 

<strong>Update()</strong>
<li>Condicional: se o ataque não estiver no seu cooldown de 3 segundos e o botão esquerdo do mouse for pressionado, o método ataque() é chamado.</li>

<strong>Ataque()</strong>
<ul>
<li>Coloca o valor da variável atacando como verdadeiro.</li>
<li>Coloca ataquePronto como falso, para que o ataque não seja realizado várias vezes seguidas ou ao mesmo tempo.</li>
<li>Cria um Animator chamado animacao, que é conectado ao componente Animator do sabre de luz.</li>
<li>SetTrigger(); ativa a trigger "Ataque" do animator do Sabre, realizando a animação de ataque do sabre.</li>
<li>Conecta o componente AudioSource do sabre á variável somSabre</li>
<li>PlayOneShot(); toca o arquivo de som referente à variável somSabreAtaque.</li>
<li>StarCoroutine(tempoAtaque()); esse método executa código separadamente do resto, que permite que mais de uma função aconteça ao mesmo tempo.</li>
<li><strong>IEnumerator tempoAtaque;</strong> inicia outra Coroutine, colisaoAtaque(). Além disso, usa o método WaitForSeconds, que pausa a Coroutine por um valor em segundos, após esse tempo passar, a execução continua. Então após o tempo dado velocidadeAtaque, ataquePronto se torna verdadeiro, permitindo que o jogador ataque novamente.</li>
<li><strong>IEnumerator colisaoAtaque;</strong> aguarda por 1 segundo, durante esse tempo a variável atacando é verdadeira e depois a muda para falsa, parando o ataque para que ele não seja realizado infinitamente.</li>
</ul>

<strong>OnTriggerEnter()</strong>
<ul>
<li>O colisor do ataque possui o atributo isTrigger. Isso impede que ele colida fisicamente com outros objeto, mas ainda permite que as funções de colisões sejam utilizadas.</li>
<li>if (other.tag == "Inimigo" && atacando); ao entrar em colisão com algo, será checado se o outro objeto (identificado por other) é um inimigo e se um ataque está sendo realizado.</li>
<li>Se sim, o método Destroy() deleta o inimigo e o número de inimigos derrotados, no script Fase, aumenta em 1.</li>
<ul>