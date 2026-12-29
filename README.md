
# Instalando MySQL com Docker

## O MySQL é um sistema de gerenciamento de banco de dados relacional de código aberto, amplamente utilizado para armazenar, organizar e recuperar dados. Ele é conhecido por sua confiabilidade, desempenho e facilidade de uso, sendo uma escolha popular para diversas aplicações web e sistemas integrados. 

### Usando Docker Compose (Recomendado para projetos e ambientes de desenvolvimento) O Docker Compose permite definir e executar aplicativos multi-container Docker usando um arquivo YAML. É ideal para gerenciar o MySQL junto com outras aplicações (como um servidor web ou backend).

-----------
### Criando os diretórios / volumes (Dados persistentes)
```Bash
sudo mkdir -p /data/mysql-app
```

-----------
Crie um diretório para o seu projeto
```Bash
mkdir mysql-docker && cd mysql-docker
```

-----------
Crie um arquivo docker-compose.yml:
```Bash
nano docker-compose.yml
```

-------------
### Cole o conteúdo YAML
```yaml
services:
  mysql:
    image: mysql:8.4 # LTS
    container_name: mysql-app
    environment:
      MYSQL_ROOT_PASSWORD: sua_senha_root
      MYSQL_DATABASE: teste_db
      MYSQL_USER: seu_user
      MYSQL_PASSWORD: sua_senha
    ports:
      - "3306:3306"
    volumes:
      - /data/mysql-app:/var/lib/mysql # host:container
    restart: always
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -u root -p\"$$MYSQL_ROOT_PASSWORD\""]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    networks:
      - mysql_network

networks:
  mysql_network:
    name: mysql_network
    driver: bridge
```

### Salve e feche o arquivo. (Em nano, pressione Ctrl+X, depois Y e Enter).

--------------
Suba os serviços com Docker Compose:
```Bash
docker compose up -d
```

---------------
Isso criará e iniciará o container MySQL em segundo plano.

----------
Verifique o status dos serviços:

```Bash
docker compose ps
```

-------------
Acessar o shell do contêiner MySQL
```Bash
docker exec -it mysql-app mysql -uroot -p
```

--------------
Será solicitada a senha que você definiu (sua_senha_segura).
Conectando-se ao MySQL
Após a instalação, você pode se conectar ao seu servidor MySQL usando um cliente MySQL, 
como o mysql-client (instalado na sua VM Debian) ou uma ferramenta gráfica como o DBeaver ou MySQL Workbench, 
usando os seguintes dados:
* Host: localhost (se você estiver na mesma VM Debian) ou o endereço IP da sua VM Proxmox/Debian (se estiver acessando de outra máquina na rede).
* Porta: 3306
* Usuário: root (ou o usuário que você criou via Docker Compose)
* Senha: A senha que você definiu (sua_senha_segura ou senha_do_usuario).

-------
### Gerenciando o MySQL

A partir do shell do MySQL, você pode executar comandos SQL para gerenciar seus dados e usuários.

#### Comandos SQL Úteis

  * **Listar usuários:**

    ```sql
    SELECT user, host FROM mysql.user;
    ```

    O `%` no campo `host` significa que o usuário pode se conectar de qualquer máquina, enquanto `localhost` restringe o acesso à máquina local.

  * **Alterar a senha de um usuário:**

    ```sql
    ALTER USER 'seu_user'@'%' IDENTIFIED BY 'SUA_NOVA_SENHA_FORTE';
    ALTER USER 'seu_user'@'localhost' IDENTIFIED BY 'SUA_NOVA_SENHA_FORTE'; -- Se aplicável
    FLUSH PRIVILEGES;
    ```

  * **Criar um novo usuário e banco de dados:**

    ```sql
    -- Cria o banco de dados se ele não existir
    CREATE DATABASE IF NOT EXISTS nome_do_banco;

    -- Remove o usuário para evitar conflitos
    DROP USER IF EXISTS 'novo_usuario'@'localhost';
    DROP USER IF EXISTS 'novo_usuario'@'%';

    -- Cria o novo usuário com senha
    CREATE USER 'novo_usuario'@'%' IDENTIFIED BY 'sua_senha_segura';

    -- Concede todas as permissões no banco de dados
    GRANT ALL PRIVILEGES ON nome_do_banco.* TO 'novo_usuario'@'%';

    -- Aplica as alterações
    FLUSH PRIVILEGES;
    ```
