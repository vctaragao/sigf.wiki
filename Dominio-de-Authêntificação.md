## Stack utilizada

- Elixir/Pheonix
- Postgress
- Ambiente de CloudRun para o deploy

#### Responsabilidades

- Autentificação do login com as informações de email e senhas passados
- Retornar token JWT


Obs:
> Funcionalidade de checagem de validação do token nas outras rotas em q precisa estar autenticados será feita pelo próprios projetos responsáveis por seus próprios dominios. Por meio do registro do `APP_SECRET` nas variaveis de projeto do gitlab, assim, a variavel podendo ser injetada em qualquer serviço que precisa por meio do pipeline de CD 
