 Respostas

### 1. Por que o arquivo .env não deve ser versionado?

O arquivo .env contém informações sensíveis, como chaves secretas e senhas. Se for enviado para o GitHub, qualquer pessoa pode ter acesso a esses dados, comprometendo a segurança do projeto.

### 2. Qual a função do pip freeze no contexto de desenvolvimento em equipe?

O comando pip freeze lista todas as dependências do projeto, permitindo que outros desenvolvedores instalem exatamente as mesmas bibliotecas e garantam o funcionamento correto do sistema.

### 3. O que pode acontecer se a SECRET_KEY for exposta?

Se a SECRET_KEY for exposta, alguém pode falsificar sessões, acessar dados protegidos e comprometer a segurança da aplicação.

### 4. Qual o papel do .gitignore em projetos colaborativos?

O .gitignore serve para impedir que arquivos desnecessários ou sensíveis sejam enviados para o repositório, mantendo o projeto organizado e seguro.
