# FaíscaPet — Wiki

**Aluno:** Eduardo Faisca Ferreira  
**Professor:** Nilson Alcides  
**Disciplina:** QTS — Qualidade e Teste de Software  
**Instituição:** ETEC Professor Basilides de Godoy  
**Data:** 20/10/2026

## Visão geral
O FaíscaPet é um sistema acadêmico de gestão de clínica veterinária desenvolvido com ASP.NET Core MVC, C#/.NET 8, Entity Framework Core e MySQL.

## Funcionalidades identificadas
- Login com autenticação por cookie.
- Cadastro de tutores com validação de CPF e e-mail duplicados.
- Cadastro de animais vinculados a tutores.
- Cadastro de veterinários.
- Agendamento de consultas com animal e veterinário.
- Relatório de consulta com diagnóstico e medicamentos/prescrição.
- Impressão do relatório pelo navegador ou salvamento em PDF.

## Páginas da documentação
- [Instalação e configuração](Instalacao-e-Configuracao.md)
- [Plano de testes](Plano-de-Testes.md)
- [Testes funcionais](Testes-Funcionais.md)
- [Testes não funcionais](Testes-Nao-Funcionais.md)
- [Relatório de qualidade](Relatorio-de-Qualidade.md)
- [Defeitos e limitações](Defeitos-e-Limitacoes.md)

> Esta Wiki documenta o escopo identificado no código e propõe cenários de teste. Registre como aprovado apenas o que foi efetivamente executado e observado.


---

# Instalação e configuração

## Requisitos
- .NET 8 SDK
- MySQL compatível
- Visual Studio ou VS Code
- Navegador atualizado

## Configuração do banco
1. Extrair ou clonar o repositório.
2. Abrir `appsettings.json` e configurar a connection string `DefaultConnection` com os dados do MySQL local.
3. Criar/selecionar a base `faiscapet`.
4. Executar `sql/clinica_faiscapet.sql` no MySQL Workbench ou phpMyAdmin.
5. Se a base já existia antes da inclusão dos campos de diagnóstico/medicamentos, conferir o esquema e executar `sql/atualizar_consultas_medicamentos.sql` uma única vez, conforme indicado no README.
6. Abrir o terminal na pasta que contém `FaiscaPet.csproj`.
7. Executar `dotnet restore`.
8. Executar `dotnet run`.
9. Abrir no navegador o endereço local indicado no terminal.

## Login demonstrativo
O README do projeto informa:
- E-mail: `admin@faiscapet.com.br`
- Senha: `FaiscaPet@123`

Use essas credenciais apenas em ambiente acadêmico local. Não publique credenciais reais. Em sistemas reais, senhas devem ser armazenadas com hash seguro e gerenciamento apropriado.

## Atenção
O aplicativo chama `EnsureCreated()` ao iniciar. Esse método cria o esquema se o banco estiver vazio, mas não atualiza automaticamente um esquema existente como uma migração. Faça backup antes de alterar uma base existente.


---

# Plano de testes

## Objetivo
Verificar os fluxos centrais do FaíscaPet, as validações de dados, os vínculos entre entidades e o relatório clínico.

## Ambiente
- ASP.NET Core MVC / .NET 8
- MySQL local
- Navegador atualizado
- Dados fictícios

## Classificação de resultado
- **Aprovado:** o comportamento observado corresponde ao esperado.
- **Reprovado:** o comportamento observado não corresponde ao esperado.
- **Não verificado:** o cenário ainda não foi executado ou não há evidência suficiente.

## Casos de teste
| ID | Cenário | Resultado esperado |
|---|---|---|
| CT01 | Login válido | Acesso à área principal |
| CT02 | Login inválido | Acesso negado |
| CT03 | CPF duplicado | Segundo cadastro rejeitado |
| CT04 | E-mail duplicado | Segundo cadastro rejeitado |
| CT05 | Cadastro de veterinário | Registro criado e exibido |
| CT06 | Cadastro de animal | Animal vinculado a tutor existente |
| CT07 | Agendamento | Consulta vinculada a animal e veterinário |
| CT08 | Campos obrigatórios inválidos | Submissão inválida rejeitada |
| CT09 | Diagnóstico | Diagnóstico pode ser salvo no relatório |
| CT10 | Medicamentos/prescrição | Campo pode ser salvo no relatório |
| CT11 | Relatório | Exibe dados do animal, tutor e veterinário, além dos dados da consulta |
| CT12 | Impressão/PDF | Relatório legível, sem cortes relevantes |

## Registro de execução
Para cada caso, anotar data, se foi executado, resultado observado, status, observações e, quando aplicável, a marcação de tempo do vídeo de demonstração.


---

# Testes funcionais

## 1. Login
1. Abrir a tela de login.
2. Entrar com as credenciais de demonstração configuradas no ambiente.
3. Confirmar que a área principal é exibida.
4. Tentar uma senha incorreta e confirmar que o acesso é negado.

## 2. Tutor e validações
1. Cadastrar um tutor com dados fictícios válidos.
2. Tentar cadastrar outro tutor com o mesmo CPF.
3. Tentar cadastrar outro tutor com o mesmo e-mail.
4. Confirmar que as duplicidades são rejeitadas e não geram novos registros.

## 3. Veterinário
1. Cadastrar um veterinário com dados válidos.
2. Confirmar que aparece na listagem e pode ser selecionado no agendamento.
3. Se houver regra de unicidade de registro profissional implementada, testar também a duplicidade; não presumir essa validação sem verificar o código/comportamento.

## 4. Animal e tutor
1. Cadastrar um animal selecionando um tutor existente.
2. Confirmar que o animal aparece na listagem com o tutor correto.

## 5. Agendamento
1. Cadastrar consulta com animal, veterinário, data/hora e motivo.
2. Confirmar que a consulta aparece na listagem.
3. Tentar enviar sem animal ou veterinário selecionado, se a interface permitir, e conferir a validação.

## 6. Relatório clínico
1. Abrir o relatório da consulta criada.
2. Conferir os dados do animal, tutor e veterinário.
3. Preencher o diagnóstico e salvar.
4. Preencher medicamentos/prescrição e salvar.
5. Atualizar ou reabrir o relatório e verificar se os dados persistiram.
6. Usar Imprimir/Salvar PDF e conferir a legibilidade do resultado.

> Não declarar um cenário como aprovado se ele não tiver sido executado.


---

# Testes não funcionais

## Usabilidade
Observar se os nomes dos campos, mensagens de validação e navegação são compreensíveis e permitem concluir os fluxos sem confusão.

## Responsividade
Conferir as páginas principais em uma janela de desktop e em uma janela estreita/dispositivo móvel. Registrar qualquer elemento cortado ou difícil de utilizar.

## Integridade dos dados
Após salvar tutor, animal, veterinário, consulta, diagnóstico e medicamentos, navegar para outra página e retornar para confirmar que os dados continuam corretos.

## Segurança básica observável
Confirmar que as páginas de gestão exigem autenticação e que credenciais inválidas são recusadas. Isso não equivale a uma auditoria completa de segurança.

## Desempenho
Registrar apenas observações qualitativas feitas durante a demonstração. Não declarar testes de carga, benchmark ou métricas de desempenho sem ferramentas e resultados documentados.


---

# Relatório de qualidade de software

**Projeto:** FaíscaPet  
**Aluno:** Eduardo Faisca Ferreira  
**Professor:** Nilson Alcides  
**Disciplina:** QTS — Qualidade e Teste de Software  
**Instituição:** ETEC Professor Basilides de Godoy  
**Data:** 20/10/2026

## Objetivo
Documentar os módulos identificados no projeto e estabelecer uma base para verificação funcional e não funcional.

## Revisão estática
O projeto utiliza ASP.NET Core MVC com .NET 8, C#, Entity Framework Core e MySQL. Foram identificados módulos de login, tutores, animais, veterinários, consultas e relatório clínico. O cadastro de tutores verifica CPF e e-mail duplicados. Os cadastros de animal e consulta verificam se os registros relacionados existem. O relatório permite salvar diagnóstico e medicamentos/prescrição.

## Evidências
O vídeo de demonstração pode ser citado como evidência apenas dos cenários claramente mostrados. A existência de uma funcionalidade no código não comprova, por si só, que ela foi executada com sucesso.

## Limitações desta revisão
- O código-fonte foi inspecionado, mas não foi confirmado nesta análise que a aplicação compila ou executa no ambiente local do aluno.
- Não foram executados testes automatizados, testes de carga ou auditoria aprofundada de segurança nesta revisão.
- A aplicação depende de conexão MySQL configurada corretamente.
- O relatório usa a impressão do navegador; é necessário conferir a prévia/PDF.

## Conclusão
A estrutura do FaíscaPet cobre os principais fluxos esperados para um sistema acadêmico de gestão veterinária. A conclusão final sobre qualidade depende da execução dos casos de teste, do registro dos resultados observados e da conferência das evidências.


---

# Defeitos e limitações

## Registro de defeitos
Não registrar defeitos fictícios. Se nenhum defeito foi observado durante os testes demonstrados, informar que nenhum defeito foi registrado na evidência analisada, sem afirmar que o sistema está livre de defeitos.

| ID | Descrição | Severidade | Como reproduzir | Situação |
|---|---|---|---|---|
| — | Nenhum defeito documentado nesta página até o momento. Atualizar caso um problema seja identificado. | — | — | A revisar após testes |

## Critérios de severidade
- **Crítica:** exposição indevida de dados, perda/corrupção de registros ou bloqueio de função essencial sem alternativa.
- **Alta:** função essencial falha sem alternativa razoável.
- **Média:** falha parcial com alternativa temporária.
- **Baixa:** problema visual ou de conveniência sem impacto relevante nos dados.

## Limitações conhecidas
- O projeto exige .NET SDK 8 e uma conexão MySQL configurada.
- Para uma base existente, deve ser feito backup e executado o script de atualização apropriado uma única vez, se necessário.
- O relatório clínico usa a impressão do navegador; o resultado deve ser conferido antes de entregar ou imprimir.
- O vídeo de demonstração comprova os passos que aparecem na gravação, mas não substitui medições de desempenho, auditoria de segurança ou testes de carga.
- O projeto contém uma credencial de demonstração descrita no README; ela deve ser usada somente localmente e nunca substitui um mecanismo seguro de senhas para produção.
- A ausência de defeitos registrados nesta página não significa que não existam defeitos; significa apenas que nenhum foi documentado aqui.

## Como registrar um defeito
Para cada problema encontrado, informe:
1. ID (por exemplo, `DEF-001`).
2. Título e descrição.
3. Severidade.
4. Ambiente e pré-condições.
5. Passos para reproduzir.
6. Resultado esperado.
7. Resultado observado.
8. Evidência (captura, trecho do vídeo ou log sem dados sensíveis).
9. Situação (Aberto, Em correção, Resolvido ou Não reproduzido).
