# Meu laboratório com Odysseus

Um registro pessoal de aprendizagem: instalei o Odysseus em uma VM Ubuntu e conectei um modelo local usando Ollama.

> Este repositório documenta a minha experiência. O código do Odysseus pertence ao projeto original; consulte o repositório upstream e a licença antes de redistribuir ou modificar o código.

## O que montei

- Windows como sistema anfitrião e Ubuntu Server 24.04 em uma VM VirtualBox.
- Odysseus e serviços auxiliares iniciados com Docker Compose.
- Ollama instalado na VM, usando o modelo `qwen3.5:0.8b` em CPU.
- Acesso à interface pelo navegador através de um túnel SSH local.

## O que consegui verificar

- A interface web do Odysseus abriu no navegador.
- O contêiner do Odysseus encontrou a API local do Ollama.
- `qwen3.5:0.8b` apareceu no seletor de modelos.

O teste de conversa chegou ao modelo, mas ele ficou muito tempo em “thinking” e não concluiu uma resposta curta. Portanto, a conexão foi confirmada; a qualidade e a velocidade desse modelo ainda não são suficientes para considerar a experiência validada.

## Etapas gerais

1. Criar a VM Ubuntu e instalar Docker/Compose.
2. Transferir e revisar o código e a licença antes de iniciar os serviços.
3. Configurar os valores locais em um arquivo `.env` privado.
4. Subir os serviços do Odysseus com Docker Compose.
5. Instalar Ollama, baixar um modelo e conectar o endpoint local.
6. Abrir a interface pelo navegador usando um túnel SSH.

## Capturas de tela

Tela inicial do Odysseus com `qwen2.5:1.5b` selecionado:

![Tela inicial do Odysseus com modelo local selecionado](docs/images/odysseus-chat.png)

## Limites deste laboratório

- A VM tem recursos modestos e o Ollama está rodando em CPU, sem GPU detectada.
- O modelo de 0,8 bilhão de parâmetros é pequeno; respostas podem ser lentas, limitadas ou repetitivas.
- Este projeto é uma demonstração pessoal, não uma instalação de produção.

## Segurança e atribuição

- Não publique `.env`, senhas, chaves de API, chaves SSH, arquivos da VM ou logs que contenham credenciais.
- Este repositório não inclui o código-fonte do Odysseus nem os pesos do modelo.
- Para conhecer o projeto e sua licença, consulte o repositório oficial: <https://github.com/odysseus-dev/odysseus>.
- Se publicar alterações ao código do Odysseus, mantenha os créditos e cumpra a licença AGPL-3.0 do projeto.

## Próximos passos

- Adicionar uma captura do seletor de modelos.
- Testar um modelo local mais capaz, avaliando memória e velocidade antes de adotá-lo.
- Documentar o próximo laboratório em uma seção separada.
