
# Introdução

O sistema de gerenciamento de consultas médicas foi desenvolvido para centralizar e facilitar o controle completo das consultas em um único painel de gerenciamento. Um único usuário, responsável pela administração, pode gerenciar todas as etapas do processo, desde o agendamento de consultas até a visualização do histórico de atendimentos. O sistema oferece funcionalidades para agendar, cancelar e modificar consultas, além de organizar as informações de pacientes e médicos, garantindo um fluxo de trabalho otimizado e sem erros.

A motivação para o desenvolvimento desse software veio da necessidade de criar uma solução simplificada e eficiente, onde um único usuário poderia gerenciar todos os aspectos relacionados às consultas médicas sem sobrecarga ou complexidade excessiva. Ao invés de depender de múltiplos sistemas ou processos manuais, buscamos oferecer uma ferramenta que permita maior controle, segurança e praticidade, tudo em um ambiente digital único e integrado.

# Padrões de projeto
## Factory Method (PacienteFactory)
O padrão Factory Method foi utilizado para a criação de instâncias de diferentes tipos de pacientes, como PacienteRegular, PacienteVIP e PacienteInfantil. Esse padrão permite que o código que utiliza essas classes não precise se preocupar com a criação específica de objetos, delegando essa responsabilidade a uma classe responsável pela instância. Isso promove um código mais flexível e fácil de manutenção.

`public class PacienteFactory {
    public static Paciente criarPaciente(String tipo) {

        // Utilizando equals para comparar strings
        if (tipo.equalsIgnoreCase("Regular")) {
            return new PacienteRegular();
        } else if (tipo.equalsIgnoreCase("VIP")) {
            return new PacienteVIP();
        } else if (tipo.equalsIgnoreCase("Infantil")) {
            return new PacienteInfantil();
        }

        // Caso o tipo seja inválido, lançar uma exceção
        throw new IllegalArgumentException("Tipo de paciente desconhecido: " + tipo);
    }
}`

## Template Method (PersistenciaDeDados)
O padrão Template Method foi implementado na classe PersistenciaDeDados, que define os métodos gerais para abrir conexão, inserir e consultar dados, e fechar a conexão. A implementação específica de cada operação de banco de dados é delegada às subclasses. Esse padrão permite que as operações de persistência sejam estruturadas de forma consistente, mas com flexibilidade para diferentes tipos de persistência.
`public abstract class PersistenciaDeDados {
    protected abstract Connection abrirConexao() throws SQLException;
    protected abstract void efetuarInsert(Paciente paciente) throws SQLException;
    protected abstract void consultarPacientes() throws SQLException;
    protected abstract void fecharConexao(Connection conexao) throws SQLException;
    
    public void executarOperacao(Paciente paciente) {
        try {
            Connection conexao = abrirConexao();
            if (conexao != null) {
                efetuarInsert(paciente);
                fecharConexao(conexao);
            }
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    public void executarConsulta() {
        try {
            Connection conexao = abrirConexao();
            if (conexao != null) {
                consultarPacientes();
                fecharConexao(conexao);
            }
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}`
## Singleton (ConsultaPersistente)
O padrão Singleton foi utilizado na classe ConsultaPersistente para garantir que exista apenas uma instância dessa classe no sistema. O objetivo é evitar múltiplas instâncias de uma classe responsável por operações de persistência de consultas, garantindo o controle centralizado da conexão e a consistência dos dados. Esse padrão é útil quando queremos garantir que um único objeto seja responsável por uma operação específica durante toda a execução do sistema.

`public class ConsultaPersistente {
    private static ConsultaPersistente instancia;

    private ConsultaPersistente() {}

    public static synchronized ConsultaPersistente getInstancia() {
        if (instancia == null) {
            instancia = new ConsultaPersistente();
        }
        return instancia;
    }

    private Connection abrirConexao() {
        // Código para abrir a conexão com o banco
    }

    public void registrarConsulta(Consulta consulta) {
        // Código para registrar uma consulta
    }

    private void fecharConexao(Connection conexao) {
        // Código para fechar a conexão
    }
}`

#Princípios de Projeto
## Princípio da Responsabilidade Única (Single Responsibility Principle - SRP)
O Princípio da Responsabilidade Única preconiza que uma classe ou módulo deve ter apenas uma razão para mudar, ou seja, cada classe deve ser responsável por uma única tarefa ou funcionalidade. No nosso software, isso pode ser observado em como cada classe está focada em uma única responsabilidade:

A classe PacienteFactory é responsável apenas por criar instâncias de diferentes tipos de pacientes.
A classe PersistenciaDeDados lida com operações gerais de persistência, como abrir conexão e inserir dados, mas não realiza nenhuma outra tarefa.
A classe ConsultaPersistente é responsável exclusivamente pela persistência das consultas no banco de dados.


`
public class PacienteFactory {
    public static Paciente criarPaciente(String tipo) {

        // Utilizando equals para comparar strings
        if (tipo.equalsIgnoreCase("Regular")) {
            return new PacienteRegular();
        } else if (tipo.equalsIgnoreCase("VIP")) {
            return new PacienteVIP();
        } else if (tipo.equalsIgnoreCase("Infantil")) {
            return new PacienteInfantil();
        }

        // Caso o tipo seja inválido, lançar uma exceção
        throw new IllegalArgumentException("Tipo de paciente desconhecido: " + tipo);
    }
}
`

## Princípio Aberto/Fechado (Open/Closed Principle - OCP)
O Princípio Aberto/Fechado estabelece que as classes devem ser abertas para extensão, mas fechadas para modificação. Isso significa que devemos ser capazes de adicionar funcionalidades a uma classe sem modificar o código existente. No nosso software, a classe PacienteFactory pode ser estendida para criar novos tipos de pacientes, sem modificar seu código, apenas adicionando novos tipos dentro da lógica de criação.


`public class PacienteFactory {

    public static Paciente criarPaciente(String tipo) {

        if (tipo.equalsIgnoreCase("Regular")) {

            return new PacienteRegular();

        } else if (tipo.equalsIgnoreCase("VIP")) {

            return new PacienteVIP();

        } else if (tipo.equalsIgnoreCase("Infantil")) {

            return new PacienteInfantil();

        }

        // Novo tipo de paciente pode ser adicionado facilmente sem modificar o código existente
        throw new IllegalArgumentException("Tipo de paciente desconhecido: " + tipo);

    }
}`

## Princípio da Inversão de Dependência (Dependency Inversion Principle - DIP)
O Princípio da Inversão de Dependência sugere que classes de alto nível não devem depender de classes de baixo nível, e sim de abstrações (interfaces ou classes abstratas). Além disso, as abstrações não devem depender de detalhes, mas sim os detalhes das implementações devem depender das abstrações. No contexto do software, o uso de abstrações como PersistenciaDeDados para definir a estrutura de operações de banco de dados e as classes concretas (como ConsultaPersistente) implementando essas abstrações reflete o princípio da inversão de dependência.

`
public class ConsultaPersistente {
    private static ConsultaPersistente instancia;

    // Construtor privado para evitar criação de instâncias fora da classe
    private ConsultaPersistente() {}

    public static synchronized ConsultaPersistente getInstancia() {
        if (instancia == null) {
            instancia = new ConsultaPersistente();
        }
        return instancia;
    }

    private Connection abrirConexao() {
        // Implementação da abertura de conexão
    }

    public void registrarConsulta(Consulta consulta) {
        // Encapsulando os detalhes da inserção de consulta
    }

    private void fecharConexao(Connection conexao) {
        // Fechar conexão encapsulado dentro da classe
    }
}
`

# Banco de Dados
## Tabela Paciente
A tabela Paciente armazena as informações básicas dos pacientes, como CPF (chave primária), nome, data de nascimento, endereço e contato.



`CREATE TABLE Paciente (

    cpf VARCHAR(11) PRIMARY KEY,

    nome VARCHAR(255) NOT NULL,

    data_nascimento DATE NOT NULL,

    endereco VARCHAR(255),

    contato VARCHAR(100)
);`

## Tabela PacienteInfantil
Esta tabela é uma especialização da tabela Paciente, com informações adicionais específicas para pacientes infantis, como nome e contato do responsável, informações pediátricas, escola e autorização para tratamentos. Ela é relacionada à tabela Paciente pela chave estrangeira paciente_cpf.


`CREATE TABLE PacienteInfantil (

    paciente_cpf VARCHAR(11) PRIMARY KEY,

    nome_responsavel VARCHAR(255) NOT NULL,

    contato_responsavel VARCHAR(100),

    informacoes_pediatricas TEXT,

    escola VARCHAR(255),

    autorizacao_tratamentos BOOLEAN,

    medico_pediatra_preferencial VARCHAR(255),

    data_cadastro_infantil DATE DEFAULT CURRENT_DATE,

    FOREIGN KEY (paciente_cpf) REFERENCES Paciente(cpf) ON DELETE CASCADE

);`
## Tabela PacienteRegular
Esta tabela armazena informações específicas para pacientes regulares, como histórico de consultas, preferências médicas, plano de saúde e periodicidade das consultas. Ela também está relacionada à tabela Paciente.


`CREATE TABLE PacienteRegular (

    paciente_cpf VARCHAR(11) PRIMARY KEY,

    historico_consultas TEXT,

    medico_preferencia VARCHAR(255),

    plano_de_saude VARCHAR(255),

    periodicidade_consultas VARCHAR(50),

    observacoes TEXT,

    FOREIGN KEY (paciente_cpf) REFERENCES Paciente(cpf) ON DELETE CASCADE

);´
## Tabela PacienteVIP
A tabela PacienteVIP contém informações adicionais para pacientes VIP, como nível de prioridade, serviços adicionais e acesso a especialistas. Ela também está relacionada à tabela Paciente.


`CREATE TABLE PacienteVIP (

    paciente_cpf VARCHAR(11) PRIMARY KEY,

    nivel_prioridade INT,

    servicos_adicionais TEXT,

    acesso_especialistas TEXT,

    data_cadastro_vip DATE DEFAULT CURRENT_DATE,

    FOREIGN KEY (paciente_cpf) REFERENCES Paciente(cpf) ON DELETE CASCADE

);`
## Tabela Medico
A tabela Medico armazena informações dos médicos, como CRM (chave primária), nome, especialidade, telefone, endereço, e-mail e data de nascimento.


`CREATE TABLE Medico (

    crm VARCHAR(10) PRIMARY KEY,

    nome VARCHAR(100) NOT NULL,

    especialidade VARCHAR(50) NOT NULL,

    telefone VARCHAR(15),

    endereco VARCHAR(255),

    email VARCHAR(100),

    data_nascimento DATE

);`
## Tabela consulta
A tabela consulta armazena as informações das consultas médicas, como ID, CPF do paciente, CRM do médico, data da consulta, motivo e observações. Ela tem chaves estrangeiras para as tabelas Paciente e Medico.


`CREATE TABLE consulta (

    id SERIAL PRIMARY KEY,

    paciente_cpf VARCHAR(11) NOT NULL,

    medico_crm VARCHAR(10) NOT NULL,

    data_consulta DATE NOT NULL,

    motivo TEXT,

    observacoes TEXT,

    FOREIGN KEY (paciente_cpf) REFERENCES paciente(cpf),

    FOREIGN KEY (medico_crm) REFERENCES medico(crm)

);`

# Conclusão
## **Conclusão**

### Lições Aprendidas com o Trabalho em Termos de Práticas de Bons Projetos de Software

Durante o desenvolvimento deste sistema de gerenciamento de consultas médicas, várias práticas de boas práticas de design e implementação de software foram aplicadas, o que contribuiu para o aprendizado e aprimoramento de habilidades. Entre as principais lições, destacam-se:

1. **Importância de Modelar o Domínio de Forma Clara**  
   A criação de tabelas bem definidas e relacionadas no banco de dados (como `Paciente`, `Medico`, `Consulta` e as tabelas especializadas para tipos de pacientes) reforçou a importância de mapear o domínio de forma clara. Ao entender as necessidades do sistema e refletir isso em um modelo de dados, foi possível criar uma estrutura de banco de dados eficiente e fácil de manter.

2. **Uso de Padrões de Projeto**  
   A utilização de padrões de projeto, como **Factory** para a criação de pacientes de diferentes tipos, **Template Method** para abstração das operações de persistência de dados e **Singleton** para garantir uma instância única de conexão com o banco de dados, proporcionou um design mais organizado e facilitou a manutenção do código. Além disso, esses padrões facilitaram a extensão do sistema no futuro, permitindo a inclusão de novos tipos de pacientes ou outras funcionalidades sem modificar o código existente.

3. **Princípios de Design**  
   A aplicação de princípios como o **Princípio da Responsabilidade Única (SRP)** e **Princípio da Inversão de Dependência (DIP)** foi essencial para garantir que o sistema fosse modular e fácil de estender. Essas práticas ajudam a manter o código limpo, organizado e flexível, facilitando a modificação e a adição de novas funcionalidades no futuro sem causar impactos no restante do sistema.

4. **Encapsulamento e Abstração**  
   A prática de encapsulamento e abstração foi fundamental para manter o sistema flexível e seguro, permitindo que as operações relacionadas à persistência de dados e gestão de pacientes fossem realizadas de maneira isolada. A abstração dos detalhes de implementação e a exposição de interfaces claras para interação com o sistema aumentaram a robustez e segurança da aplicação.

### Dificuldades Encontradas

1. **Gerenciamento de Relacionamentos Complexos no Banco de Dados**  
   Durante a modelagem do banco de dados, surgiram dificuldades ao gerenciar os relacionamentos entre as tabelas, especialmente ao lidar com tabelas especializadas (como `PacienteInfantil`, `PacienteRegular` e `PacienteVIP`) que necessitavam de chaves estrangeiras apontando para a tabela `Paciente`. Embora o uso de chaves estrangeiras tenha sido eficaz para garantir a integridade referencial, houve desafios em manter o relacionamento adequado entre os tipos de pacientes e a tabela principal de pacientes sem causar problemas de integridade.

2. **Abstração das Operações de Persistência**  
   Embora a implementação dos padrões de projeto como **Template Method** e **Singleton** tenha melhorado a organização do código, houve dificuldades em abstrair completamente as operações de persistência de forma que fossem reutilizáveis em diferentes partes do sistema. Às vezes, as operações precisavam ser adaptadas para diferentes contextos, o que exigiu uma atenção extra para garantir que as abstrações fossem flexíveis o suficiente para acomodar mudanças.

3. **Desafios com a Validação de Dados**  
   A validação de dados inseridos pelo usuário, como CPF, CRM e datas, se mostrou um desafio. A validação correta desses dados é crucial para garantir a integridade do sistema, e a abordagem inicial para validação de CPF e CRM não foi totalmente eficaz, o que exigiu ajustes para garantir que os dados estivessem formatados corretamente antes de serem inseridos nas tabelas.

4. **Testes e Depuração**  
   Realizar testes de integração e garantir que todas as partes do sistema se comunicassem corretamente foi uma tarefa complexa, especialmente com as múltiplas interações entre o banco de dados e as classes de negócios. A depuração de problemas relacionados a SQL e conexões de banco de dados também foi uma dificuldade, já que o sistema interage com o banco de dados de maneira frequente e qualquer falha nesse processo impactaria diretamente no funcionamento do sistema.

### Considerações Finais

Este projeto proporcionou um aprendizado significativo sobre boas práticas de desenvolvimento de software, desde o planejamento da estrutura do banco de dados até a aplicação de padrões de projeto e princípios de design. As dificuldades encontradas foram importantes para reforçar a necessidade de um planejamento adequado e de um processo contínuo de validação e testes. No futuro, com a expansão do sistema, as lições aprendidas neste projeto servirão como base para a implementação de novas funcionalidades, mantendo o código modular, flexível e de fácil manutenção.

# Autores
## Carlos Eduardo Limirio Posso
## Otávio Mazzutti da Paixão
## Rafael Luiz Gonçalves dos Santos
