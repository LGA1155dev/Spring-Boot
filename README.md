
<p align="center">

<img src="https://raw.githubusercontent.com/marwin1991/profile-technology-icons/refs/heads/main/icons/spring_boot.png" alt="Spring Boot" width="200" />

</p>


<h1 align="center"> Spring Boot do Zero </h1>

## Contagem:

## 📅 Dia 1

Hoje no dia 1, começamos nosso projeto spring direto a pratica com o objetivo de construir uma aplicação real de venda de produtos, onde de começo criamos uma entidade chamada Category onde ficaram nossos produtos.

```java

public class Category {

	private Long id;
	private String name;
	
	public Category () { }
	
	public Category(Long id, String name)   {
		this.id = id;
		this.name = name;
	}
	
	public Long getId () {
		return this.id;
	} 
	
	public void setId (Long id) {
		this.id = id;
	} 
	
	public String getName () {
		return this.name;
	}
	
	public void setName (String name) {
		this.name = name;
	}
}
```

Criado nossa classe chamada categoria onde deve conter os atributos de name e id que no caso toda categoria deve ter um nome e um id, vamos adicionar a verificação de se existe um objeto com o mesmo hash. Entretando, antes disso só dando uma explicação, criamos a classe categoria primeiro porque uma categoria não depende de um produto, mas um produto nescessita de uma categoria, por isso criamos a categoria primeiro.

Agora para comparar e ver se existe um objeto com o mesmo hash fazemos:

```java

    @Override
    public int hashCode () {
        final int prime = 31;
        int result = 1;
        result = prime * result + ((id == null) ? 0 : id.hashCode());
        return result;
    }

```

E podemos também colocar a verificação atraves de um metodo chamado equals que é mais demorado porém mais eficiente:

```java

    @Override
    public boolean equals (Object obj) {
        if (this == obj)
            return true;
        if (this == null)
            return false;
        if (getClass() != obj.getClass())
            return false;
        Category other = (Category) obj;
        if (id == null) {
            if (other.id != null)
                return false;
        } else if (!id.equals(other.id))
            return false;
        return true;
    }

```


Deixando então a classe Category dessa forma:

```java
   public class Category {
   	public Long id;
   	public String name;
   	
   	public Category () { }
   	
   	public Category (Long id, String name) {
   		this.id = id;
   		this.name = name;
   	}
   	
   	public Long getId () {
   		return this.id;
   	}
   	
   	public void setId (Long id) {
   		this.id = id;
   	}
   	
   	public String getName () {
   		return this.name;
   	}
   	
   	public void setName (String name) {
   		this.name = name;
   	}
   	
   	@Overrid
   	public int hashCode () {
   		final int prime = 31;
   		int result = 1;
   		result = prime * result + ((id == null) ? 0 : id.hashCode());
   		return result;
   	}
   	
   	
   	@Override
    	public boolean equals (Object obj) {
        	if (this == obj)
           	 	return true;
       	 if (this == null)
            		return false;
        	if (getClass() != obj.getClass())
            		return false;
        	Category other = (Category) obj;
        	if (id == null) {
            		if (other.id != null)
                		return false;
       	 } else if (!id.equals(other.id))
           		 return false;
        	return true;
    }
}
```


## 📅 Dia 2

Agora vamos falar  sobre controladores Rest e suas principais funções, mas antes disso, Oque caralhos é um controlador Rest?

Um controlador REST é basicamente uma classe anotada com @RestController que basicamente vai tratar requisições do tipo HTTP (HyperText Transfer Protocol) e vai devolver pra a aplicações os dados formatadinhos em JSON e XML. Se ficou meio confuso olha essa explicação:

Imagina que o controlador REST é tipo um garçom, qual é a função do garçom? pegar seu pedido, tratar ele ou anotar, ele vai lá na cozinha, procura o prato e te devolve o prato pronto com aquela carnezinha mal passada. Basicamente isso.

Agora você sabe oque é um Controlador REST e sua função no Spring, mas sabe oque é uma anotation?

Basicamente uma anotation vai dizer pro Spring como ele deve tratar aquela classe, tipo, classes anotadas com @RestController vão ser tratadas de uma forma, classes anotadas com @Entity vão ser tratadas de outra forma e assim vai.

É como se a anotation fosse um rotulo no seu pedido pra dizer "trata essa classe ai dessa forma aqui"



Agora vamos para a pratica, mostrando oque vamos fazer em cada passo. Primeiro passo iremos criar uma classe chamada CategoryResource que será nosso grande RestController da aplicação e iremos definir uma anotation para essa classe e fazer um metodo get basico para pegar todas as categorias:

```java

@RestController // isso define que a classe é um controler
@RequestMapping(value = "/categories") // isso define a rota padrão da classe.
public class CategoryResource {
	
	@GetMapping()
	public ResponseEntity<List<Category>> findAll() {
		List<Category> list = new ArrayList(); // basicamente uma lista de categorias
		list.add(new Category(1L, "Books")); // adiciono uma categoria com nome "Books" e id 1
		list.add(new Category(2L, "Electronic")); // adiciono uma nova categoria chamada "Electronic" id 2
		return ResponseEntity.ok().body(list); // retorno a resposta da entidade, chamo o metodo ok que é pra retornar aquele status code 200, chamo o metodo body() e coloco uma list dentro do body
	}
}

```

Oque aconteceu ai basicamente já expliquei, mas como o afegão médio não entendeu eu explico denovo.
Nós criamos essa classe CategoryResource pra ser o Controlador Rest da nossa aplicação, logo ele vai se virar  e ter as rotas da aplicação dentro dele pegou a vizão?
E temos uma anotation que automatiza isso de meio que "falar" pro Spring que ele é nosso controlador rest, chamado "RestController" só essa anotation basta, o java já pegou a ideia.

Logo após podemos também definir uma rota padrão para que sempre que o usuario queira acessar por exemplo um metodo para listagem de produtos, ele precise apenas colocar essa rota e cabou. Para isso utilizamos a anotation "RequestMapping" que vai dizer pro java "Olha só, esse cara aqui (essa classe) vai poder ser acessada por essa rota aqui", e a rota é bem simples apenas colocar um parenteses depois do "RequestMapping" e colocar entre aspas o nome da rota. Por exemplo:

ResquestMapping("/categories")

ou se preferir imitar minha aplicação bem sufisticada, brincadeira. Pode colocar um value antes da aspa e o simbolo de igual pra dizer que o valor da rota (nome) é esse, exemplo:

RequestMapping(value = "/categories")

O ceu é o limite meu brother, pode colocar como você quiser. Agora você deve estar se perguntando "Ok, mas porque caralhos tenho que colocar essa maldita barra?"

Isso meu jovem é por um motivo interessante, se você não colocar a barra o java não vai identificar isso por você e colocar a barra, e isso pode dar um conflito porque é como se a url da pagina tivesse junto com a rota, imagina isso que merda ia ser se sua aplicação fosse desse jeito, você deixava de colocar uma simples barra e teria que colocar a url assim pra acessar a rota:

http://localhost:8080categories

Cara, isso dá uma dor de cabeça só de olhar, dei um exemplo só com a localhost mas imagina pra uma url que é de um tamanho consideravel, então é melhor colocar a barra por dois pontos, um para a web saber diferenciar oque é uma rota e oque faz parte do dominio e o segundo é para a organização da url da pagina, organizar em barra fica muito mais bonitinho, agora compara a url acima toda mal feita com essa:

http://localhost:8080/categories

Isso simplesmente foi da agua pro vinho... sensacional, além de simples resolve um problema de organização e conflitagem. 

Mas voltando ao assunto, nós criamos a classe Category Resource e depois criamos um metodo chamado findAll que serve justamente para retornar uma lista de categorias, se você esqueceu, relaxa vou ser filha da puta de mandar você voltar não, dá uma relembrada aqui:

```java
@RestController // isso define que a classe é um controler
@RequestMapping(value = "/categories") // isso define a rota padrão da classe.
public class CategoryResource {
	
	@GetMapping()
	public ResponseEntity<List<Category>> findAll() {
		List<Category> list = new ArrayList(); // basicamente uma lista de categorias
		list.add(new Category(1L, "Books")); // adiciono uma categoria com nome "Books" e id 1
		list.add(new Category(2L, "Electronic")); // adiciono uma nova categoria chamada "Electronic" id 2
		return ResponseEntity.ok().body(list); // retorno a resposta da entidade, chamo o metodo ok que é pra retornar aquele status code 200, chamo o metodo body() e coloco uma list dentro do body
	}
}
```

Olhou? criamos então um metodo chamado findAll que retornará para nós meros mortais uma resposta da Entidade que como é um generic podemos envelopar uma <> brakets ou breakets não sei o nome de ssa porra até hoje. E então colocamos que terá uma uma Lista de categorias e por fim o nome do metodo que é findAll

Após isso nós iremos pegar essa Lista de categorias e iremos criar um novo objeto apartir dela chamado list e lembre-se, não podemos instanciar uma interface, basicamente o List é uma interface, na lingua tupiniquim significa que não podemos criar um objeto a partir dessa interface List, então temos duas opções, ou chorar ou instanciar o objeto com uma classe que implementa a List assim teremos alguns metodos e etc da interface List. No codigo ficaria:

```java
List<Category> list = new ArrayList();
```

Porque nesse caso, a classe ArrayList implementa a interface List.
Logo após vamos criar duas categorias, uma chamada "Books" e caso você seja um macaco prego é basicamente uma categoria de livros obviamente, e junto vamos criar outra categoria chamada "Electronic" que vai ser uma categoria contendo produtos eletronicos.
E lembre-se a categoria está vindo sem nenhum produto, lembrou do primeiro dia onde agente explicou o porque a categoria vem primeiro justamente porque a categoria pode vir pro banco de dados sem nenhum produto registrado como já estamos fazendo porém não faz sentido nenhum um produto ir pro banco de dados sem uma categoria, pegou a vizão?

Logo depois já criamos nossa primeira categoria como já explicamos em demonstração seria:

```java

list.add(new Category(1L, "Books"));

```

E depois de criar essa categoria e colocar dentro da lista de categoriar com o list.add vamos criar outra categoria só pra ter um número par. Agora a categoria vai se chamar "Electronic" e terá o id 2.

em codigo java ficaria:

```java

list.add(new Category(2L, "Electronic"));

```

paizão agora que criamos as duas categorias só partir pro abraço e retornar a resposta da entidade que vai nos trazer o status 200 OK falando que deu certo e irá retornar a lista de categorias no corpo da requisicão ficando:

```java

return ReponseEntity.ok().body(list);

```

logo depois tá feito, já concluimos as etapas:

[X] Criar classe CategoryResource

[X] Defini-la como controlador rest

[X] Definir a rota padrão como "/categories"

[X] Criar o metodo get para listar categorias

[X] Criar e instanciar nossa lista de categorias

[X] Criar categorias como "Books" ou "Electronics" com id's 1 e 2

[X] Retornar a lista de categorias no corpo da resposta da Entidade

Ficando no final assim o código:

```java

@RestController
@RequestMapping(value = "/categories")
public class CategoryResource {

	@GetMapping
	public ResponseEntity<List<Category>> listAll () {
		List<Category> list = new ArrayList();
		list.add(new Category(1L, "Books"));
		list.add(new Category(2L, "Electronics"));
		return ResponseEntity.ok().body(list);
	}
}

```

E é assim que finalizamos o dia 2, rendeu bastante explicação mas porque eu quis me aprofundar um pouco e explicar o porque de cada comando sem jogar varias anotações e comandos na sua tela.
Expero que tenha gostado do dia 2, nos vemos agora no dia 3...

