# Lista de Requisitos
## Requisitos Funcionais
| Número do requisito | Descrição | Dependências | Esforço | Relevância | Risco |
| ------------------- | --------- | ------------ | ------- | ---------- | ----- |
| 1 | Realizar Login | 0 | alto | Alta | Alto |
| 2 | Ver DashBoard para visualizar informações gerais como jogos em altas, notícias, streams online etc. | 3 | alto | Alta | Alto |
| 3 | Criar Perfil | 0 | Médio | Alta | Alto |
| 4 | Vincular conta ao Discord | 0 | Alto | Alto | Alto |
| 5 | Trocar de senha | 0 | Alto | Alta | Alto |
| 6 | Procurar times online para jogar (Criação de time automática) | 0 | Alto | Alta | Alto |
| 7 | Criar time (Criação de time manual) | 0 | Baixo | Alto | Baixo |
| 8 | Configurar time (privado/público, jogo, etc) | 0 | Médio | Alto | Baixo |
| 9 | Preencher time (Procurar usuários que estejam procurando time) | 1 | Baixo | Alto | Baixo |
| 10 | Adicionar usuário ao time | 0 | Baixo | Alto | Baixo |
| 11 | Remover usuário do time | 0 | Baixo | Alto | Baixo |
| 12 | Direcionar time para a sala de Discord | 0 | Baixo | Alto | Baixo |
| 13 | Ver times públicos criados | 0 | Médio | Médio | Baixo |
| 14 | Solicitar para entrar em um time | 1 | Baixo | Médio | Baixo |
| 15 | Trocar de nick | 1 | Baixo | Baixa | Baixo |
| 16 | Procurar jogo | 1 | Alto | Alta | Baixo |
| 17 | Adicionar Jogo | 1 | Médio | Média | Baixo |
| 18 | Definir jogo como favorito | 1 | Baixo | Baixa | Baixo |
| 19 | Ver usuários que jogam o jogo | 2 | Baixo | Baixa | Baixo |
| 20 | Procurar usuário | 1 | Médio | Alta | Baixo |
| 21 | Adicionar amigo | 1 | Baixo| Alta | Baixo |
| 22 | Remover Amigo | 1 | Baixo | Alta | Baixo |
| 23 | Ver lista de amigos | 1 | Baixo | Baixa | Baixo |
| 24 | Ver o que o usuário está jogando no momento | 2 | Baixo | Baixa | Baixo |
| 25 | Ver Perfil | 1 | Baixo | Baixa | Baixo |



## Requisitos Funcionais
| Número do requisito | Descrição | Dependências | Esforço | Relevância | Risco |
| ------------------- | --------- | ------------ | ------- | ---------- | ----- |
| 1 | Cadastrar um usuário com email e senha ou utilizando Single Sign On para puxar dados | Nenhum | Médio | Alta | Alto |
| 2 | O usuário faz login utilizando o formato como foi criado email e senha ou SSO | 1 | Médio | Alta | Alto |
| 3 | Página Dashboard para ver os jogos em alta, notícias, streams no momento etc  | Nenhum | Alta | Alta | Baixo |
| 4 | Página de usuário onde irá marcar jogos preferidos, sobre, trocar de senha, trocar de nick etc | Nenhum | Alta | Alta | Alto |
| 5 | Página de buscar pessoas para jogar um jogo a sua escolha, assim conectando todos para jogar juntos | 4 | Alta | Alta | Alto |
| 6 | Página específica para suporte dos usuários | 1, 2 | Alta | Alta | Alto |
| 7 | Amigos adicionados | 4, 5 | Baixo | Médio | Alto |
| 8 | Integração ao Discord, para criar sala para jogarem juntos | 4, 5 | Baixo | Médio | Alto |

## Requisitos não Funcionais
| Número do requisito | Descrição | Dependências | Esforço | Relevância | Risco |
| ------------------- | --------- | ------------ | ------- | ---------- | ----- |
| 1 | Os players tem de se juntar de acordo com os jogos que eles gostam e não pode demorar muito para encontrar outros jogadores  | Nenhum | Baixo | Baixo | Baixo |
| 2 | A segurança do sistema é respeitar a privacidade dos dados, além de seguir a risca as regras do LGPD mantendo os 3 pilares da segurança | Nenhum | Alto | Alto | Alto |
| 3 | O sistema precisa ficar disponível 24/7 para sempre ter como os usuários poderem procurar pessoas novas para conhecer e jogar | Nenhum | Baixo | Médio | Baixo |
| 4 | Deve ser de fácil uso | Nenhum | Alto | Alto | Baixo |
| 5 | Tempo de falha | Nenhum | Alto | Alto | Alto |
| 6 | Tempo que demora pra reiniciar após uma falha | 5 | Alto | Alto | Alto |
| 7 | Porcentual de eventos que causam falhas | 5, 6| Alto | Alto | Alto |
| 8 | Número de telas de ajuda | Nenhum | Baixo | Médio | Alto |