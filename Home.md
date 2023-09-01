
***
**Avaliação da xUnit **


xUnit é um framework open source para testes unitários para .NET. O xUnit foi desenvolvido pelo .NET Framework 2.0 com o objetivo de ser uma melhoria do antigo NUnit. Adicionalmente inclui uma boa extensibilidade para classes de testes e métodos de testes.
 
Extensões no VSCode necessárias para utilização da ferramenta: 
.Net Runtime Install Tool
.Net Core Test Explorer
C#
C# Dev Kit
A seguinte explicação foi utilizada com o código do meu repositório localizado em:
https://github.com/pdsfilho/Xunit_Test

Vantagens do xUnit:

1 - Extensibilidade com Fact e Theory

xUnit é mais extenso que outros frameworks de testes unitários para .NET. Ele permite criar novos atributos para controle de testes, incluindo funcionalidades para expandir a classe Asset com Contains, DoesNotContain, Equal, NotEqual, InRange e NotInRange. 

xUnit suporta dois tipos de testes unitários chamados de Facts and Theories. 


1.1 - [Fact] Testa condições invariantes e é geralmente utilizado quando existe a necessidade de um teste unitário sem argumentos no método.

Exemplo:

`[Fact(DisplayName = "Given integer numbers, sum should succeed")]`
    `public void Test_Add()`
    `{`
        `//Arrange`
        `const int resultExpected = 4;`
        `const int pOne = 1;`
        `const int pTwo = 3;`

        `//act`
        `var resultActual = Class1.Add(pOne,pTwo);`
        
        `//Assert`
        `Assert.Equal(resultExpected, resultActual);`
    `}`

Por padrão, o [Fact] é subdividido em três partes:

Arrange: aqui ocorre a definição das variáveis que a suíte de testes irá receber.
Act: fica no meio do processo, é onde o resultado atual dos testes é computado
Assert: e por final, aqui será onde o valor atual será afirmado se condiz com o esperado.

1.2 - [Theory] permite executar o mesmo método várias vezes e com valores diferentes.
 
Exemplo:
`public class UnitTest2`
`{`
    `[Theory]`
    `[InlineData(5,1,3,7)]`
    `[InlineData(11,13,15,17)]`
    
    `public void Test_OddNumbers_WithInlineData(int a, int b, int c, int d)`
    `{`
        `Class1 class1= new Class1();`
        `Assert.True(class1.IsOddNumber(a));`
        `Assert.True(class1.IsOddNumber(b));`
        `Assert.True(class1.IsOddNumber(c));`
        `Assert.True(class1.IsOddNumber(d));`
    `} `
`}`

[Theory] possui a inserção dos valores através do atributo [InlineData]

2 - Remoção de TestFixtures, Setups e Teardowns

xUnit eliminou Fixtures, Setups e Teardowns, pois foi informado que o setup de pertest e o teardown criavam códigos verbosos que eram difíceis de entender e difíceis de debugar, causando códigos desnecessários para serem executados antes de cada teste.

Desvantagens

1 - Pouca documentação.
Por ser um framework relativamente novo, usuários relatam que sua documentação ainda não é o suficiente para pesquisas. Fora isso, a comunidade .NET é entusiasmada em ajudar outros desenvolvedores de formas externas.

Conclusão

Por ser uma junção de diversas outras ferramentas além de um NUnit melhorado e mais atualizado, o xUnit é a melhor opção para criar suítes de testes em dias modernos para a plataforma .NET


Vídeo no formato lightning talk da ferramenta:

https://drive.google.com/file/d/1zUbHpaaNBUWqreiaZcrMebJyBNOtME1L/view?usp=sharing



***
