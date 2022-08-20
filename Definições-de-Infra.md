## Cloud a ser utilizada
Provedor de cloud escolhido foi a GCLOUD

### Ambiente de deploy

Para o monolito principal será utilizado o produto **App Engine** _padrão_, com uma instância B1 para o API do backend e uma instância F1 para o single-page front-end

A escolha do ambiente do APP engine foi devido a não necessidade de grande controle e costumização do embiente de infra desse projeto, assim, podendo deixar essas preocupações para o próprio provedor de cloud utilizado. O contrário será utilizar um Google Kubernets Engine - GKE ou um Google Compute Engine - GCE para conseguir um controle costumizavel da infraestrutura

![Distribuição de serviços da glcoud entre mais controle e menos controle de infra](https://i.stack.imgur.com/Yhdh8.png)

Para esquerda temos maior possibilidade de customização do ambiente de infra, porém mais trabalho de configuração e manutenção. Para a direita temos menor possibilidades de costumização, porem menos trabalho de configuração e manutenção.

### Padrão VS Flexivel

A escolhe para o ambiente _padrão_ do **App Engine** e não para o ambiente _flexivel_ foi devido ao baixo custo do ambiente _padrão_ já que ele possui uma cota minima gratuita:

- 28h/dia para instâncias de front-end (F1)
- 9h/dia para instâncias de back-end (B1)

#### Referências

- https://cloud.google.com/appengine/docs/the-appengine-environments
- https://cloud.google.com/appengine/docs/standard
- https://cloud.google.com/appengine/docs/standard/php-gen2/runtime
- https://stackoverflow.com/questions/52258053/why-choosing-google-kubernetes-engine-instead-of-google-appengine

---

## Banco de Dados

Solução de banco de dados utilizada será o **Cloud SQL** com uma instância do Posgress
 
#### Referências
- https://cloud.google.com/sql/mysql