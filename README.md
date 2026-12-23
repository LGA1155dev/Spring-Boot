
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

