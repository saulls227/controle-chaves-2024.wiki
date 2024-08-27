# 1. Introdução.
## 1.1 Finalidade.
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto IFPI
Instituto Federal do Piauí, desenvolvido na disciplinas de ANÁLISE E PROJETO DE SISTEMAS, O Projetos de Software, que possui como cliente principal a diretoria do IFPI.

## 1.2 Escopo

Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Uso

![diagramade drawio02 07 drawio](https://github.com/saulls227/controle-chaves-2024/assets/163913912/f16a3f74-8ef2-4a4f-bdde-ffbc14314c6c)

## 2.1 Atores de Casos de Uso

|Ator| Descrição|
|-----|---------|

# 3.2.2 Lógica de tela das Responsabilidadedes
** Classes**: Posse
** Responsabilidade**: cadastrar() - Cadastrar a posse de uma chave para um usuário.

|Vigilante| Ele ira cadastra e manter os dados do do usuário, ele poderá consultar os dados,fase cadastramento,liberação da posse da chave .|
|Usuário| Ele pode registrar entrada e saída, Pode consultar seus dados, solicitar a chave.|
|Servidor| Ele pode gerencia os dados dando a posse da chave, Transferi a posse da chave.|

## 2.2 Descrições de Casos de Uso

| Caso de Uso|Descrição |
|------------|----------|
| Tirar a posse da chave | Fase um registro de entrada e saída da chave com data e hora.  |
| Manter Chaves "CRUD"|  Ele pode Create, Read, Update, Delete, e verifica com que esta a posse da chave, Ele poderá consultar os dados, realizar o cadastramento e liberar a posse da chave.” |
| Consultar a posse da chave.| Poderá consultar com quem está a chave fazendo a localização dela.  |
| Transferir posse da chave|  O usuário que está na posse da chave poderá transferir para outro usuário que solicitou a chave.|
| Solicita a posse da chave| Ele poderá solicitar a chave e receberá a notificação se a chave  estiver com outra pessoa para fazer a transferência para si ou para o outro.|
# 3. Visão Lógica


![saul19 08 2024 drawio](https://github.com/user-attachments/assets/89462ec7-7b09-47d5-89b7-2bef957955c8)

## 3.1 Classe
## 3.2 Colaboração entre Classes
. O objetivo deste tópico é apresenta as principais colaboração entre as classes para executa suas funções dentro do sistema.
## 3.2.1 cartão CRC

![Captura de tela_20-8-2024_162746_docs google com](https://github.com/user-attachments/assets/1829735f-f5d5-43b2-890e-cfb9d6f7a099)

### 3.2.2 Lógica das Responsabilidades
**Classes**: Posse
**Responsabilidade**: cadastrar() - Cadastar a posse de uma chave
para um usuário.

- Verifica se o usuário (matricula)existe.
- Criar objeto usuário com a matricula repassada.
- Verifica se o chave (código)existe.
- Criar objeto chave.
- Verificar se a Chave está disponivel.
- Verificar se o usuário tem autorização.
- add data de entregada Chave.
- Mudar a Chave para indisponivel.


**Responsabilidade**: Devolver() - Retirar a posse de uma chave
para um usuário.

- Cadastra o usuário da posse da chave.
- Data e Hora da devilução da chave.
- Mudar a chave para disponível.

**Responsabilidade**: retirar()-Retirar a posse de uma chave de um usuário.

- Verificar se a chave (código) existe.

- Add data e hora da devolução da chave.

- Mudar status do sistema (chave disponível).

**Responsabilidade**: pesquisar()-pesquisar a posse da chave.

- Se uma chave for informada, verificar se a chave existe.

- Exibir os dados de usuário que está com a chave.

- Caso contrário, se um usuário for informado, verificar se este usuário existe.

- Exibir os dados da chave que está de posse do usuário.

**Responsabilidade**: emAberto()-Lidtar todas as chaves não devolvidas.
- Filtrar  e verifica as posses que não tem data re hora de devolução registradas.
- Verifica  e retorna as posses que estão em aberto.
-  retornar uma lista com todas as posses em aberto.

**Responsabilidade**: notificacao()-Gerar notificação para todos os usuário que não devolveram as chaves.
- Enviar uma mensagem ao usuário para a devolução da(s) chave(s).
- Verifica todas as pessoas em aberto.
- Notificar os usuários das posses que estão próximas ou que ultrapassaram o limite.