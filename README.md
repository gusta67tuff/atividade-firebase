# Portal Saúde & Bem-Estar

Aplicação web em Flask (Jinja2) com banco de dados no Firebase Firestore. Permite calcular IMC e percentual de gordura, guardar o histórico de medidas com foto, definir metas, acompanhar a evolução em gráfico e administrar usuários em um painel de administrador.

## Funcionalidades

- Cadastro e login de usuários (perfis `user` e `admin`)
- Cálculo de IMC, peso ideal e % de gordura corporal
- Histórico de medidas com foto de evolução
- Metas de peso e de % de gordura, com progresso
- Gráfico evolutivo (Chart.js)
- Painel administrativo

## Tecnologias

Python, Flask, Firebase Admin SDK (Firestore), Jinja2, Chart.js, python-dotenv e Gunicorn.

## Como rodar

1. Clone o repositório e entre na pasta:

   ```
   git clone https://github.com/gusta67tuff/atividade-firebase
   cd atividade-firebase
   ```

2. Instale as dependências:

   ```
   pip install -r requirements.txt
   ```

3. Configure o Firebase: no console do Firebase, vá em **Configurações do projeto > Contas de serviço > Gerar nova chave privada**. Salve o arquivo na raiz do projeto com o nome `firebase-credentials.json` (ele já está no `.gitignore`).

4. Crie o arquivo `.env` a partir do exemplo:

   ```
   cp .env.example .env
   ```

   Se deixar `SECRET_KEY`, `ADMIN_EMAIL` e `ADMIN_SENHA` vazios, o app gera os valores na primeira execução e grava no `.env`. O administrador padrão é criado no Firestore com esse e-mail e senha.

5. Inicie o servidor:

   ```
   flask --debug run
   ```

   Acesse em `http://127.0.0.1:5000`.

## Variáveis de ambiente

Os nomes estão em `.env.example` (sem valores).

| Variável | Para que serve |
|---|---|
| `SECRET_KEY` | Chave secreta da sessão do Flask |
| `ADMIN_EMAIL` | E-mail do administrador padrão |
| `ADMIN_SENHA` | Senha do administrador padrão |
| `FIREBASE_CREDENTIALS_JSON` | Conteúdo do JSON de credenciais do Firebase (usado na hospedagem) |
| `FIREBASE_CREDENTIALS_PATH` | Caminho do arquivo de credenciais (padrão: `firebase-credentials.json`) |

## Estrutura de pastas

```
config/     settings.py (variáveis, uploads) e firebase_config.py (conexão com o Firestore)
services/   regras de negócio: auth_service, saude_service, tracking_service
routes/     rotas (Blueprints): public, auth, user e admin
utils/      decorators, uploads, formatação e recursos
templates/  páginas HTML (Jinja2)
static/     css, js, imagens e uploads/evolucao/<user_id>/
tests/      testes com um Firestore falso em memória
```

## Testes

```
python -m unittest discover -s tests -v
```

## Referências

- **Percentual de gordura:** fórmula de Deurenberg, `%G = 1,20 × IMC + 0,23 × idade − 10,8 × sexo − 5,4` (sexo: 1 = homem, 0 = mulher).
- **Faixas de classificação da gordura** (definidas em `services/saude_service.py`, `FAIXAS_GORDURA`):

  | Classe | Homens | Mulheres |
  |---|---|---|
  | Essencial | até 6% | até 14% |
  | Atlético | 6% a 14% | 14% a 21% |
  | Fitness | 14% a 18% | 21% a 25% |
  | Aceitável | 18% a 25% | 25% a 32% |
  | Obesidade | acima de 25% | acima de 32% |

  Essas faixas seguem a tabela de classificação de gordura corporal da American Council on Exercise (ACE).

## Deploy

- **Render:** o `Procfile` usa `web: gunicorn app:app`. Cadastre `SECRET_KEY`, `ADMIN_SENHA` e `FIREBASE_CREDENTIALS_JSON` nas variáveis de ambiente. No plano gratuito o disco é efêmero: as fotos enviadas somem quando o container reinicia.
- **Vercel:** o `vercel.json` já direciona todas as rotas para `app.py`. O disco é somente leitura, então o envio de fotos não funciona.

## Equipe

- Gustavo
- Diego
