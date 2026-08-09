# Anotações — Projeto Web Services com Spring Boot e JPA/Hibernate

---

## 1. Fundamentos Java

**PreparedStatement**
Usado para fazer inserções (e outras operações) no banco de dados de forma "regrada": você escreve o SQL com parâmetros (`?`) e define o valor de cada um antes de executar. Evita SQL Injection, porque o valor nunca é interpretado como parte do comando SQL. Também é mais performático quando o mesmo comando é executado várias vezes. No projeto, o Hibernate gera isso automaticamente por baixo dos panos.

**equals e hashCode**
Usa-se quando se quer que dois objetos sejam comparados pelo **conteúdo** (valores dos atributos), e não pelo endereço de memória (padrão do Java).
Regra: se dois objetos são `equals()`, eles precisam ter o mesmo `hashCode()`. O contrário não é obrigatório.
`Set`, `HashMap` e o próprio Hibernate dependem disso para funcionar corretamente. Nas entidades JPA, o ideal é implementar `equals`/`hashCode` baseado só no **id**.

**Serializable**
Usado para transformar um objeto em uma sequência de bytes, permitindo salvá-lo em arquivo, enviá-lo pela rede ou guardá-lo na memória. Funciona como um aviso ao sistema de que os dados daquela classe podem ser convertidos e recuperados depois. É uma interface marcadora (sem métodos).
Nas entidades, costuma vir acompanhado de:
```java
private static final long serialVersionUID = 1L;
```
que identifica a versão da classe para garantir compatibilidade na "des-serialização".

**Maven**
Ferramenta da Apache que ajuda a criar e organizar programas, principalmente em Java. Baixa dependências externas, junta o código e gera o produto final (`.jar`) de forma rápida e automática. O arquivo central de configuração é o `pom.xml`, onde ficam as dependências (Spring Web, Spring Data JPA, H2, PostgreSQL etc.) e a versão do projeto.

---

## 2. Hibernate e JPA

- **JPA** (*Jakarta Persistence API*) é uma **especificação** — um conjunto de regras/interfaces para o mapeamento objeto-relacional em Java.
- **Hibernate** é uma **implementação** dessa especificação. Conecta o código Java ao banco de dados, transformando dados do banco em objetos e vice-versa (ORM).
- **Hibernate Core**: contém praticamente tudo que faz o Hibernate funcionar.
- **Hibernate EntityManager**: fornece a implementação da especificação JPA.
- **Spring Data JPA** fica acima disso tudo: usa o Hibernate por baixo dos panos, mas oferece interfaces como `JpaRepository` que já implementam CRUD pronto.

O JPA/Hibernate tenta mapear automaticamente todo atributo simples de uma entidade (`@Entity`) para uma coluna do banco. Quando o atributo é **outro objeto** (outra entidade, uma lista), é preciso indicar o tipo de relacionamento (`@OneToMany`, `@ManyToOne`, `@ManyToMany`, `@OneToOne`) — senão o Hibernate não sabe como mapear.

---

## 3. Spring — IoC e Beans

**Bean**
Objeto Java instanciado, configurado e gerenciado pelo container **IoC** (Inversão de Controle) do Spring. Com isso, não é preciso usar `new` manualmente — o Spring cria e injeta os objetos (Injeção de Dependência).

Formas de declarar um bean:
- Anotações de estereótipo: `@Component`, `@Service`, `@Repository`, `@RestController`.
- Método `@Bean` dentro de uma classe `@Configuration`.

**@Repository**
Camada responsável por acessar o banco de dados. Ao herdar de `JpaRepository<Category, Long>`, a interface já ganha métodos prontos: `save`, `findById`, `findAll`, `deleteById`, etc.
- `Category` → entidade que ele controla.
- `Long` → tipo do atributo `@Id` (chave primária).

```java
public interface CategoryRepository extends JpaRepository<Category, Long> {
}
```

**@Service**
Camada de regras de negócio. Aqui ficam validações, orquestração entre repositórios, lançamento de exceções de negócio. Chama o `@Repository` (nunca o contrário).

**@RestController** (camada que recebe requisições HTTP)
```java
@RestController
@RequestMapping(value = "/users")
public class UserResource {
    ...
}
```
Equivale a `@Controller` + `@ResponseBody` — os retornos dos métodos vão direto no corpo da resposta HTTP (JSON).

**@Configuration**
Indica que a classe faz parte da configuração da aplicação; nela podem existir métodos `@Bean`.

**TestConfig**
Classe (geralmente `@Configuration` + `@Profile("test")`) usada para configurar o ambiente de testes, populando o banco H2 com dados iniciais (**database seeding**).

**Profiles (dev/test/prod)**
O `application.properties` permite alternar entre bancos: **H2** (em memória, leve, usado em dev/test) e **PostgreSQL** (usado em produção, no Heroku).

---

## 4. Mapeamento de Entidades

**Entidades do projeto**
- `User` — entidade base, com CRUD completo.
- `Category` — relacionada a `Product`.
- `Product` — relacionado a `Category` (muitos-para-muitos) e a `OrderItem`.
- `Order` (Pedido) — tem data (`Instant`), status (`Enum OrderStatus`), relacionado a `User`, `OrderItem` e `Payment`.
- `OrderItem` — entidade associativa entre `Order` e `Product`, com dados extras (quantidade, preço), por isso usa **chave primária composta**.
- `Payment` — relacionamento **um-para-um** com `Order`.

**Datas com Instant e padrão ISO 8601**
`Instant` representa um ponto no tempo em UTC, evitando problemas de fuso horário. ISO 8601 é o formato de texto trocado com o front-end (`2023-08-08T14:30:00Z`).
```java
@JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd'T'HH:mm:ss'Z'", timezone = "GMT")
private Instant moment;
```

**Enum OrderStatus**
Representa o conjunto fixo de estados do pedido (`WAITING_PAYMENT`, `PAID`, `SHIPPED`, `DELIVERED`, `CANCELED`). No banco é salvo como código numérico.

**Associação muitos-para-muitos com @JoinTable**
Quando duas entidades se relacionam N-para-N sem precisar de dados extras (ex: `Product` e `Category`), o JPA cria a tabela intermediária automaticamente:
```java
@ManyToMany
@JoinTable(name = "tb_product_category",
    joinColumns = @JoinColumn(name = "product_id"),
    inverseJoinColumns = @JoinColumn(name = "category_id"))
private Set<Category> categories = new HashSet<>();
```

**Muitos-para-muitos com dados extras (OrderItem)**
Quando a tabela associativa precisa guardar informação própria (quantidade, preço no momento da compra), não se usa `@ManyToMany` simples — a tabela vira uma entidade própria, com chave primária composta (Order + Product).

**Payment — associação um-para-um**
```java
@OneToOne
@MapsId
private Order order;
```
`@MapsId` indica que a chave primária de `Payment` é a mesma de `Order` (compartilham o id).

---

## 5. Chave primária composta e outras anotações JPA

**@Embeddable**
Indica que uma classe não representa uma tabela própria no banco, mas sim um conjunto de atributos que será incorporado em outra entidade. Serve para reutilizar um grupo de campos em diferentes entidades, ou representar um objeto de valor.

**@EmbeddedId**
Usado quando a chave primária é composta por mais de um campo. No projeto, aparece na entidade `OrderItem`:
```java
@EmbeddedId
private OrderItemPK id = new OrderItemPK();
```
`OrderItemPK` é uma classe `@Embeddable` com `Order order` e `Product product`, que juntos formam a chave primária.

**@Transient**
Indica que um atributo da entidade não deve ser mapeado/persistido no banco (o Hibernate ignora esse campo ao salvar/carregar). Útil para campos calculados em tempo de execução — por exemplo, o **subtotal** de um `OrderItem` (quantidade × preço).

**Cascade**
Permite que operações do banco realizadas em uma entidade pai sejam propagadas automaticamente para as entidades filhas relacionadas (ex: deletar um pedido e deletar os itens do pedido junto). Tipos comuns: `CascadeType.ALL`, `PERSIST`, `REMOVE`, `MERGE`. Usar `REMOVE` com cuidado.

**Classe auxiliar**
Classe criada para concentrar métodos que ajudam outras classes, evitando repetição de código e deixando o projeto mais organizado. Fornece funcionalidades reutilizáveis usadas em vários pontos do projeto que compartilham a mesma lógica.

---

## 6. findById vs getReferenceById

| | `findById(id)` | `getReferenceById(id)` |
|---|---|---|
| Consulta o banco | Imediatamente (SELECT na hora) | Só quando os dados forem acessados (lazy) |
| Retorno | `Optional<T>` | Um proxy da entidade |
| Quando usar | Quando precisa **ler** os dados | Quando só precisa **referenciar** o objeto (ex: associar em outro objeto, ou remover) sem ler os dados antes |

Em versões mais antigas do Spring Data JPA, `getReferenceById` se chamava `getOne`.

---

## 7. Camada REST — endpoints e tratamento de erros

**Verbos HTTP e anotações**
- `@GetMapping` → buscar (`findById`, `findAll`)
- `@PostMapping` → inserir (create)
- `@PutMapping` → atualizar (update)
- `@DeleteMapping` → deletar (delete)

**@PathVariable**
Captura um valor que faz parte da URL (ex: `/users/3`) e passa como parâmetro para o método do controller.
```java
@GetMapping(value = "/{id}")
public ResponseEntity<User> findById(@PathVariable Long id) {
    User obj = service.findById(id);
    return ResponseEntity.ok().body(obj);
}
```

**Tratamento de exceção (findById, delete, update)**
Em vez de deixar o erro estourar cru para o usuário, cria-se:
1. Exceção customizada, ex: `ResourceNotFoundException`.
2. Classe `@RestControllerAdvice` com métodos `@ExceptionHandler` que capturam a exceção e devolvem uma resposta JSON padronizada com o status HTTP correto (`404` para não encontrado, `400`/`422` para violação de integridade no delete).

```java
@ExceptionHandler(ResourceNotFoundException.class)
public ResponseEntity<StandardError> resourceNotFound(ResourceNotFoundException e, HttpServletRequest request) {
    StandardError err = new StandardError();
    err.setStatus(HttpStatus.NOT_FOUND.value());
    err.setMessage(e.getMessage());
    return ResponseEntity.status(HttpStatus.NOT_FOUND).body(err);
}
```

---

## 8. Banco H2 e perfis

**H2**: banco de dados relacional em memória, usado em desenvolvimento e testes — leve, não precisa instalar nada, reinicia zerado a cada execução.
**Test profile**: configura a aplicação para rodar com H2 e popular o banco automaticamente com dados de exemplo (via `TestConfig`), facilitando testar os endpoints sem cadastro manual.
Em produção (deploy), o banco troca para **PostgreSQL**.

---

## 9. Heroku e Deploy

**Heroku**: plataforma como serviço em nuvem (PaaS) que permite criar, colocar em produção, gerenciar e escalar aplicativos sem se preocupar com configuração manual de servidores ou infraestrutura de rede.

**Passos do deploy**
1. Criar o app no Heroku e provisionar um banco PostgreSQL (add-on).
2. Instalar o PostgreSQL localmente.
3. Configurar profile de produção apontando para as variáveis de ambiente do Heroku (`DATABASE_URL`).
4. Obter/gerar o script SQL a partir do banco PostgreSQL local.
5. Executar esse script SQL no servidor remoto.
6. Instalar o Heroku CLI.
7. Fazer o deploy do sistema (`git push heroku main` ou integração com GitHub).
8. Testar o sistema em produção.
