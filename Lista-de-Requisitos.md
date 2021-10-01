# Lista de Requisitos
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