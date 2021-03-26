1. Definindo ESI											

> > E S I (Execute Scope Instances), é um Modelo de Programação Orientada a Objetos, de forma simples e eficaz, que atende a todos os 5 Princípios S O L I D:										

> > 1. > S — Single Responsiblity Principle (Princípio da responsabilidade única)
> > > > * Uma classe deve ser especializada em um único assunto e possuir apenas uma responsabilidade dentro do software, ou seja, a classe deve ter uma > > > > > única tarefa ou ação para executar.

> > 2. > O — Open-Closed Principle (Princípio Aberto-Fechado)
> > > > * Objetos ou entidades devem estar abertos para extensão, mas fechados para modificação, ou seja, quando novos comportamentos e recursos precisam > > > > > ser adicionados no software, devemos estender e não alterar o código fonte original.

> > 3. > L — Liskov Substitution Principle (Princípio da substituição de Liskov)
> > > > * Uma classe derivada deve ser substituível por sua classe base.

> > 4. > I — Interface Segregation Principle (Princípio da Segregação da Interface)
> > > > * Uma classe não deve ser forçada a implementar interfaces e métodos que não irão utilizar.

> > 5. > D — Dependency Inversion Principle (Princípio da inversão da dependência)
> > > > * Dependa de abstrações e não de implementações.										

2. A Estrutura ESI											

> > Atualmente temos a estruturas mais comuns como Business (Negócio), Repository (Repositório de Dados) e Entity (Tipo de Dados). Onde a Business invoca Repository, acoplando tudo em um Método de Negócio. A Controller por sua vez chama a Business para exposição em APIs, etc....

> > Veja como fica com ESI:
> > > > * A Business não invoca Repository e vice-versa. E nem precisa, pois a Controller se encarrega de fazer esta negociação entre as duas camadas;
> > > > * Na Controller você ""junta"" as Camadas Business x Repository, de forma simples e bem estruturada, onde cada Instância adicionada no Espoco fica disponivel para outras Controllers e outros Escopos, assim por diante;
> > > > * A Entity (Tipo de Dados) representada na TData carregada na ESIControllerBase fica disponível e atualizada para cada chamada das Instâncias ESIBusinessBase e ESIRepositoryBase;
> > > > * O Sistema fica totalmente desacoplado, pois cada Instância de Classes Business e Repository fazem e executam uma única função bem específica.

3. Conhecendo Controller											

> > Controller é o Motor da ESI, que faz o Gerenciamento e a Execução dos Escopos e Instâncias.

4. Conhecendo Business											

> > Business é onde se apresenta todas as Regras de Negócio aplicada em uma Instancia de Classe individual, onde abrange:
> > > > * Cada IF, ou Condição de Negócio;
> > > > * Cada Validação de Dados;
> > > > * Cada Formatação de Dados;
> > > > * Cada Existência de Dados.

5. Conhecendo Repository											

> > No Repository são gerenciadas as informações, os dados.
> > Aqui somente temos as seguintes funcionalidades:
> > > > * Inclusão de Dados;
> > > > * Atualização de Dados;
> > > > * Exclusão de Dados;
> > > > * Consulta e Listagem de Dados.

6. Conhecendo Global											

> > No Global são gerenciadas tanto Repository quanto Business. Aqui temos as duas funcionalidades.
> > Para isto, os Metodos devem ter as Assinaturas: 
> > > > * void (IESIConfigurationBusiness<TData> esiConfiguration)
> > > > * void (IESIConfigurationRepository<TData> esiConfiguration)

7. Programação Sem IFs											

> > Todo "IF" é uma condição de Regra de Negócio. Sendo assim deve somente ser usada na Business.
> > A classe ESIBusinessBase<TData>, conforme já explicado anteriormente tem a Proriedade Success (bool) que, atende a qualquer condição ""IF"".

8. Tipo de Dados com ESI											

> > Com a Estrutura ESI, é imprescindível que o Entity (Tipo de Dados), representado na TData das Instancias ESIBusinessBase, ESIRepositoryBase e ESIControllerBase, seja muito bem estruturado para atender a todo o Ciclo de Vida de uma Controller e seus Escopos. Para isso, sugerimos uma Estrutura de Dados Fortemente Tipada que tenha 3 Sub-Estruturas básicas:
> > > > * DataInput - Entrada Inicial de dados pela Controller;
> > > > * DataManager - Manipulação dos Dados elaborada pelas Instâncias ESIBusinessBase e ESIRepositoryBase. Aqui podemos ter uma Estrutura Dinâmica de Dados. Por Exemplo: DataSet, XMLDocument, etc... Estruturas que podem ser Modificadas durante o Ciclo de Vida de uma Controller. OBS: Não precisa de exposição, pois somente serve internamente para Manipulação de Dados;
> > > > * DataOutput - Estrutura dos Dados de Saida, de Retorno.