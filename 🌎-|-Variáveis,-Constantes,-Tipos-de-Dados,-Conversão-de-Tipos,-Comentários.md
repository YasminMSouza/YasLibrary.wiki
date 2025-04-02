##  - Variáveis
Para declarar uma váriavel precisa usar a palavra 'var'. Sempre que for armazenar um valor quer pode ser mudado durante a execução do código, deve usar 'var'. É possível declarar mais de uma variável na mesma linha.

Exemplos:
```swift
// Em uma única linha
var x = 0
var valido = true
var meuTexto = "Este é um texto"

// Variáveis
var x = 0, y = 10, z = 100
var string1 = "Primeira string", string2 = "Segunda string"
```

## - Constantes
Para declarar uma constante é usada a palavra 'let'. O valor dela não pode ser alterado, quando o valor é atribuído não pode ser modificado.

Exemplo:
```swift
let helloWorld = "Hello world!"

// Tentando atribuir um novo valor (aqui vai dar erro)
helloWorld = "Novo valor"
```

### - Tipos de Dados
Pense nos tipos de dados como definindo a “natureza” ou “essência” dos dados. Eles dizem ao Swift como interpretar e manipular as informações. 

`String`: O tipo de dados String representa informações textuais. Ele é usado para armazenar qualquer coisa que possa ser escrita ou exibida, como nomes, endereços, frases e até mesmo código.
Exemplo:
```swift
let name = "Yasmin"
var message = "Olá!"
```

`Int`: O tipo de dados Int representa números inteiros. Inteiros são usados em contadores, cálculos e para representar quantidades.
Exemplo:
```swift
let age = 20
```


## Em Swift, temos três tipos de dados principais para representar números com casas decimais, `Float, Double e Decimal`. Todos eles manipulem valores fracionários, eles diferem em sua precisão e uso de memória.

`Float`: É usado 32 bits de memória para armazenar o valor, tem uma precisão mais baixa.
Exemplo:
```swift
let floatNumber: Float = 0.00001
```

`Double`: É a escolha mais comum para representar números de ponto flutuante (número com virgula, decimal) em Swift. Ele usa 64 bits de memória para armazenar seu valor, é o dobro do Float.
Exemplo:
```swift
let doubleNumber: Double = 0.00001
```

`Decimal`: É utilizado no tratamento de cálculos financeiros onde a precisão é MUITO importante. Ele tem alta precisão, especialmente para números com um grande número de casas decimais. Ele é menos eficiente "computacionalmente" do que Double ou Float por conta do seu foco em precisão.
```swift
let decimalNumber: Decimal = 0.00001
```

`Bool`: O tipo de dados Bool representa valores booleanos(true ou false), eles só vão retornar `TRUE` ou `FALSE`. Bools são para a tomada de decisões no código, ajudando você a criar instruções condicionais e expressões lógicas.
```swift
let isAdmin = true
var hasError = false
```