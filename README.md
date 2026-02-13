# Welcome to your CDK TypeScript project

This is a blank project for CDK development with TypeScript.

The `cdk.json` file tells the CDK Toolkit how to execute your app.

## Useful commands

* `npm run build`   compile typescript to js
* `npm run watch`   watch for changes and compile
* `npm run test`    perform the jest unit tests
* `npx cdk deploy`  deploy this stack to your default AWS account/region
* `npx cdk diff`    compare deployed stack with current state
* `npx cdk synth`   emits the synthesized CloudFormation template

Este projeto é um exemplo de uma aplicação CDK (Cloud Development Kit) escrita em TypeScript. O CDK é uma ferramenta de desenvolvimento que permite criar e gerenciar infraestrutura na AWS (Amazon Web Services) de forma programática.

A estrutura do projeto é a seguinte:

- O arquivo `bin/teste-cdk-free.ts` é o ponto de entrada do projeto. Ele contém o código que define a pilha (stack) do CDK. Neste arquivo, uma instância da classe `TesteCdkFreeStack` é criada e adicionada à pilha do CDK. A classe `TesteCdkFreeStack` estende a classe `cdk.Stack` do CDK.

- O arquivo `lib/teste-cdk-free-stack.ts` contém a implementação da classe `TesteCdkFreeStack`. Neste arquivo, você pode adicionar recursos da AWS, como filas SQS, buckets S3, etc. No exemplo fornecido, uma fila SQS é criada com uma visibilidade de tempo de 300 segundos.

- O arquivo `lib/meu-cdk-stack.ts` contém a implementação da classe `MeuCdkStack`. Neste arquivo, um bucket S3 é criado com a propriedade `versioned` definida como `true`.

- O arquivo `cdk.json` contém a configuração do CDK, como a versão do CDK e as extensões do CDK a serem usadas.

- O arquivo `test/teste-cdk-free.test.ts` contém exemplos de testes unitários para a classe `TesteCdkFreeStack`. No exemplo fornecido, um teste é definido para verificar se a fila SQS é criada corretamente.

Para executar o projeto, você pode usar o comando `npx cdk deploy` para implantar a infraestrutura na AWS. Certifique-se de ter as credenciais corretas configuradas e as dependências do CDK instaladas.

Espero que isso ajude a entender como funciona esse projeto! Se você tiver mais perguntas, é só me avisar.
