Objetivo: Empacotamento de uma aplicação Java em contêiner Docker para garantir portabilidade e padronização do ambiente de execução.



Passos Realizados:

    Build da Aplicação: Utilizei o Maven para compilar o projeto e gerar o artefato executável. O comando mvn clean package gerou o arquivo JAR na pasta target, contendo todas as dependências necessárias.

    Desenvolvimento do Endpoint: Implementei um HelloController básico para validar a comunicação HTTP. Isso foi necessário para substituir a página padrão de erro (404) e confirmar que o Spring Boot está respondendo corretamente às requisições.

    Configuração do Dockerfile:

        Imagem Base: Optei pela eclipse-temurin:17-jdk-slim por ser otimizada e compatível com a versão 17 do JDK utilizada no projeto.

        Isolamento: Defini um diretório de trabalho próprio (/app) e configurei a cópia seletiva do JAR para manter a imagem leve.

        Exposição: Mapeei a porta 8080, padrão do servidor embutido Tomcat.

    Deploy e Teste:

        Construí a imagem com docker build e iniciei o contêiner mapeando as portas entre o host e o Docker (-p 8080:8080).

        A validação foi feita via navegador, confirmando o sucesso da inicialização do serviço e a acessibilidade do endpoint criado.


Arquivos Entregues:

    Dockerfile: Com as instruções de construção da imagem.

    HelloController.java: Classe de teste para validação de rota.
