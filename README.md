 PA-trabalho
 Projeto: Sistema de Controle de Estoque e Vendas para Cantina

 1. Introdução

A ideia de desenvolver esse projeto surgiu da vontade de criar algo que pudesse ser útil na prática. Escolhi fazer um sistema de controle de estoque e vendas para uma cantina, com o objetivo de facilitar a organização dos produtos e tornar o registro das vendas mais simples. Minha intenção foi desenvolver um site funcional, que realmente pudesse ajudar no dia a dia de uma cantina.

 2. Interpretação

Durante o desenvolvimento, percebi que administrar uma cantina pode ser mais complicado do que parece. É necessário controlar os produtos, acompanhar o estoque, registrar as vendas e saber quais produtos precisam ser repostos. Pensando nisso, entendi que um sistema digital poderia facilitar bastante essas tarefas e evitar alguns erros que podem acontecer com controles feitos manualmente.

 3. Resolução

Para desenvolver o projeto, utilizei Python, Flask, HTML, CSS e SQLite. Ao longo do processo, fui criando as funcionalidades aos poucos, como o cadastro de produtos, o registro de vendas, a atualização automática do estoque e o histórico de vendas. Também decidi acrescentar um sistema de login, com acesso diferente para administradores e funcionários, para deixar o projeto mais completo e organizado. Durante essa construção, encontrei algumas dificuldades, mas fui resolvendo cada problema e melhorando o sistema.

 4. Conclusão

Com esse projeto, consegui aprender muito mais sobre programação e desenvolvimento de sistemas. No começo, algumas partes pareciam difíceis, principalmente configurar o ambiente e fazer as funcionalidades funcionarem corretamente. Porém, conforme fui avançando, consegui entender melhor como tudo se conecta. Fico satisfeito com o resultado, porque não desenvolvi apenas uma página de internet, mas um sistema que possui funções reais e que pode ser utilizado para facilitar a administração de uma cantina. Foi uma experiência importante para meu aprendizado e para minha evolução na área de desenvolvimento de sistemas.
#
#
#
#
#









1. Python e Flask — app.py
O Python controla o funcionamento do sistema, enquanto o Flask conecta as páginas ao banco de dados e gerencia os acessos.
    conexao.execute("""        CREATE TABLE IF NOT EXISTS produtos (            id INTEGER PRIMARY KEY AUTOINCREMENT,            nome TEXT NOT NULL,            preco_venda REAL NOT NULL,            quantidade_estoque INTEGER NOT NULL        )    """)    conexao.execute("""        CREATE TABLE IF NOT EXISTS vendas (            id INTEGER PRIMARY KEY AUTOINCREMENT,            data_venda DATETIME DEFAULT CURRENT_TIMESTAMP,            valor_total REAL NOT NULL        )    """)    conexao.execute("""        CREATE TABLE IF NOT EXISTS itens_venda (            id INTEGER PRIMARY KEY AUTOINCREMENT,            venda_id INTEGER NOT NULL,            produto_id INTEGER NOT NULL,            quantidade INTEGER NOT NULL,            preco_unitario REAL NOT NULL        )    """)    conexao.execute("""        CREATE TABLE IF NOT EXISTS usuarios (            id INTEGER PRIMARY KEY AUTOINCREMENT,            nome TEXT NOT NULL,            usuario TEXT UNIQUE NOT NULL,            senha TEXT NOT NULL,            cargo TEXT NOT NULL,            ativo INTEGER DEFAULT 1        )    """)    conexao.commit()    conexao.close()def login_obrigatorio(funcao):    @wraps(funcao)    def verificar(*args, **kwargs):        if "usuario_id" not in session:            return redirect("/login")        return funcao(*args, **kwargs)    return verificardef administrador_obrigatorio(funcao):    @wraps(funcao)    def verificar(*args, **kwargs):        if "usuario_id" not in session:            return redirect("/login")        if session.get("cargo") != "Administrador":            flash("Você não tem permissão para acessar essa área.")            return redirect("/")        return funcao(*args, **kwargs)    return verificar@app.route("/configurar", methods=["GET", "POST"])def configurar():    conexao = conectar()    quantidade = conexao.execute(        "SELECT COUNT(*) FROM usuarios"    ).fetchone()[0]
   #
   #
   #



3. Banco de dados — SQLite
O banco de dados é criado automaticamente pelo Python. Não precisamos escrever um arquivo SQL separado para criar as tabelas.

Estas são as quatro tabelas utilizadas:

Tabela produtos
CREATE TABLE produtos (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nome TEXT NOT NULL,
    preco_venda REAL NOT NULL,
    quantidade_estoque INTEGER NOT NULL
);


Tabela vendas
CREATE TABLE vendas (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    data_venda DATETIME DEFAULT CURRENT_TIMESTAMP,
    valor_total REAL NOT NULL
);


Tabela itens_venda
CREATE TABLE itens_venda (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    venda_id INTEGER NOT NULL,
    produto_id INTEGER NOT NULL,
    quantidade INTEGER NOT NULL,
    preco_unitario REAL NOT NULL
);


Tabela usuarios
CREATE TABLE usuarios (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nome TEXT NOT NULL,
    usuario TEXT UNIQUE NOT NULL,
    senha TEXT NOT NULL,
    cargo TEXT NOT NULL,
    ativo INTEGER DEFAULT 1
);


O arquivo cantina.db é gerado automaticamente quando o programa é iniciado. Ele não é um arquivo de texto comum.
3. HTML — templates/index.html
É a página principal, onde aparecem os produtos, as vendas e as opções disponíveis para cada tipo de usuário.

<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Controle da Cantina</title>

    <link rel="stylesheet"
    href="{{ url_for('static', filename='style.css') }}">
</head>

<body>

<div class="container">

    <header>
        <h1>Controle da Cantina</h1>
        <p>Bem-vindo, {{ session.nome }}!</p>
        <p>Cargo: {{ session.cargo }}</p>
    </header>

    {% for mensagem in get_flashed_messages() %}
        <div class="mensagem">{{ mensagem }}</div>
    {% endfor %}

    <section class="secao">
        <h2>Menu do sistema</h2>

        {% if session.cargo == "Administrador" %}
            <p><a href="/painel">Painel administrativo</a></p>
            <p><a href="/usuarios">Gerenciar usuários</a></p>
        {% endif %}

        <p><a href="/sair">Sair do sistema</a></p>
    </section>

    {% if session.cargo == "Administrador" %}
    <section class="secao">
        <h2>Cadastrar produto</h2>

        <form action="/cadastrar" method="POST">

            <input type="text" name="nome"
            placeholder="Nome do produto" required>

            <input type="number" name="preco"
            placeholder="Preço" step="0.01" min="0.01" required>

            <input type="number" name="quantidade"
            placeholder="Quantidade" min="0" required>

            <button type="submit">Cadastrar produto</button>

        </form>
    </section>
    {% endif %}

    <section class="secao">
        <h2>Produtos disponíveis</h2>

        <div class="produtos">

            {% for produto in produtos %}

                <div class="produto">

                    <h3>{{ produto.nome }}</h3>

                    <p>
                        Preço: R$
                        {{ "%.2f"|format(produto.preco_venda) }}
                    </p>

                    <p>
                        Estoque:
                        {{ produto.quantidade_estoque }} unidades
                    </p>

                    {% if produto.quantidade_estoque > 0 %}
                    <form action="/vender" method="POST">

                        <input type="hidden" name="produto_id"
                        value="{{ produto.id }}">

                        <input type="number" name="quantidade"
                        placeholder="Quantidade vendida"
                        min="1"
                        max="{{ produto.quantidade_estoque }}"
                        required>

                        <button type="submit">
                            Registrar venda
                        </button>

                    </form>
                    {% else %}
                        <p>Produto indisponível.</p>
                    {% endif %}

                    {% if session.cargo == "Administrador" %}
                    <form action="/excluir_produto/{{ produto.id }}" method="POST">
                        <button type="submit"
                        onclick="return confirm('Deseja excluir este produto?')">
                            Excluir produto
                        </button>
                    </form>
                    {% endif %}

                </div>

            {% else %}

                <p>Nenhum produto cadastrado.</p>

            {% endfor %}

        </div>
    </section>

    <section class="secao">
        <h2>Histórico de vendas</h2>

        <table>
            <thead>
                <tr>
                    <th>Venda</th>
                    <th>Data</th>
                    <th>Valor total</th>
                </tr>
            </thead>

            <tbody>
                {% for venda in vendas %}
                    <tr>
                        <td>#{{ venda.id }}</td>
                        <td>{{ venda.data_venda }}</td>
                        <td>
                            R$ {{ "%.2f"|format(venda.valor_total) }}
                        </td>
                    </tr>
                {% else %}
                    <tr>
                        <td colspan="3">Nenhuma venda realizada.</td>
                    </tr>
                {% endfor %}
            </tbody>
        </table>

    </section>

</div>

</body>
</html>



4. HTML — templates/login.html
É a tela utilizada para entrar no sistema ou criar o primeiro administrador.

<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login - Cantina</title>

    <link rel="stylesheet"
    href="{{ url_for('static', filename='style.css') }}">
</head>

<body class="pagina-login">

    <div class="caixa-login">

        <h1>Controle da Cantina</h1>

        {% if configuracao %}
            <h2>Criar administrador</h2>
            <p>Cadastre a primeira conta do sistema.</p>

            <form action="/configurar" method="POST">

                <input type="text" name="nome"
                placeholder="Nome completo" required>

                <input type="text" name="usuario"
                placeholder="Nome de usuário" required>

                <input type="password" name="senha"
                placeholder="Crie uma senha (mínimo 8 caracteres)"
                minlength="8" required>

                <button type="submit">Criar administrador</button>

            </form>

        {% else %}

            <h2>Entrar no sistema</h2>
            <p>Informe seus dados de acesso.</p>

            <form action="/login" method="POST">

                <input type="text" name="usuario"
                placeholder="Usuário" required>

                <input type="password" name="senha"
                placeholder="Senha" required>

                <button type="submit">Entrar</button>

            </form>

        {% endif %}

        {% for mensagem in get_flashed_messages() %}
            <div class="mensagem">{{ mensagem }}</div>
        {% endfor %}

    </div>

</body>
</html>



5. HTML — templates/painel.html
Página exclusiva do administrador, com informações sobre faturamento, vendas e estoque.

<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Painel Administrativo</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
</head>
<body>

<div class="container">

    <header>
        <h1>Painel Administrativo</h1>
        <p>Bem-vindo, {{ session.nome }}!</p>
        <p>Área exclusiva do administrador</p>
    </header>

    <section class="secao">
        <h2>Resumo do sistema</h2>

        <div class="painel">
            <div class="card-resumo">
                <h3>Faturamento de hoje</h3>
                <p>R$ {{ "%.2f"|format(faturamento) }}</p>
            </div>

            <div class="card-resumo">
                <h3>Vendas de hoje</h3>
                <p>{{ total_vendas }}</p>
            </div>

            <div class="card-resumo">
                <h3>Produtos cadastrados</h3>
                <p>{{ total_produtos }}</p>
            </div>
        </div>

        <h3 class="titulo-alerta">Produtos com estoque baixo</h3>

        {% for produto in estoque_baixo %}
            <div class="alerta">
                {{ produto.nome }} — {{ produto.quantidade_estoque }} unidades
            </div>
        {% else %}
            <p>Não existem produtos com estoque baixo.</p>
        {% endfor %}
    </section>

    <section class="secao">
        <h2>Gerenciamento</h2>

        <p><a href="/">Voltar para a página inicial</a></p>
        <p><a href="/usuarios">Gerenciar usuários</a></p>
        <p><a href="/sair">Sair do sistema</a></p>
    </section>

</div>

</body>
</html>



6. HTML — templates/usuarios.html
Página para cadastrar funcionários, definir cargos e ativar ou desativar contas.

<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gerenciar Usuários</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
</head>
<body>

<div class="container">

    <header>
        <h1>Gerenciar Usuários</h1>
        <p>Cadastro e controle de funcionários</p>
    </header>

    {% for mensagem in get_flashed_messages() %}
        <div class="mensagem">{{ mensagem }}</div>
    {% endfor %}

    <section class="secao">
        <h2>Cadastrar novo usuário</h2>

        <form action="/cadastrar_usuario" method="POST">

            <input type="text" name="nome"
            placeholder="Nome completo" required>

            <input type="text" name="usuario"
            placeholder="Nome de usuário" required>

            <input type="password" name="senha"
            placeholder="Senha (mínimo 8 caracteres)"
            minlength="8" required>

            <select name="cargo" required>
                <option value="">Selecione o cargo</option>
                <option value="Funcionário">Funcionário</option>
                <option value="Administrador">Administrador</option>
            </select>

            <button type="submit">Cadastrar usuário</button>

        </form>
    </section>

    <section class="secao">
        <h2>Usuários cadastrados</h2>

        <table>
            <thead>
                <tr>
                    <th>Nome</th>
                    <th>Usuário</th>
                    <th>Cargo</th>
                    <th>Status</th>
                    <th>Ação</th>
                </tr>
            </thead>

            <tbody>
                {% for usuario in usuarios %}
                <tr>
                    <td>{{ usuario.nome }}</td>
                    <td>{{ usuario.usuario }}</td>
                    <td>{{ usuario.cargo }}</td>
                    <td>
                        {% if usuario.ativo == 1 %}
                            Ativo
                        {% else %}
                            Desativado
                        {% endif %}
                    </td>
                    <td>
                        {% if usuario.id != session.usuario_id %}
                        <form action="/usuarios/status/{{ usuario.id }}" method="POST">
                            <button type="submit">
                                {% if usuario.ativo == 1 %}
                                    Desativar
                                {% else %}
                                    Ativar
                                {% endif %}
                            </button>
                        </form>
                        {% else %}
                            Sua conta
                        {% endif %}
                    </td>
                </tr>
                {% else %}
                <tr>
                    <td colspan="5">Nenhum usuário cadastrado.</td>
                </tr>
                {% endfor %}
            </tbody>
        </table>

    </section>

    <section class="secao">
        <a href="/painel">Voltar ao painel</a>
    </section>

</div>

</body>
</html>



7. CSS — static/style.css
O CSS é responsável pelo visual do site, incluindo cores, botões, cartões, tabelas e organização das páginas.

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f1f5f9;
    color: #1e293b;
    padding: 35px;
}

.container {
    max-width: 1100px;
    margin: auto;
}

header {
    background: #172554;
    color: white;
    padding: 30px;
    border-radius: 12px;
    margin-bottom: 30px;
}

header h1 {
    font-size: 30px;
    margin-bottom: 8px;
}

header p {
    color: #cbd5e1;
}

h2 {
    margin-bottom: 20px;
    color: #172554;
}

.secao {
    background: white;
    padding: 25px;
    border-radius: 12px;
    margin-bottom: 25px;
    box-shadow: 0 3px 12px #00000008;
}

.painel {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 18px;
    margin-bottom: 25px;
}

.card-resumo {
    background: #eff6ff;
    border-left: 5px solid #2563eb;
    padding: 22px;
    border-radius: 10px;
}

.card-resumo h3 {
    color: #475569;
    font-size: 15px;
    margin-bottom: 12px;
}

.card-resumo p {
    color: #172554;
    font-size: 26px;
    font-weight: bold;
}

.titulo-alerta {
    margin: 15px 0;
    color: #172554;
}

.alerta {
    background: #fef3c7;
    color: #92400e;
    padding: 12px;
    border-radius: 7px;
    margin-bottom: 8px;
}

form input {
    padding: 12px;
    border: 1px solid #cbd5e1;
    border-radius: 7px;
    margin: 5px;
    font-size: 14px;
}

button {
    background: #2563eb;
    color: white;
    border: none;
    padding: 12px 18px;
    border-radius: 7px;
    cursor: pointer;
    font-weight: bold;
}

button:hover {
    background: #1d4ed8;
}

.produtos {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 18px;
}

.produto {
    border: 1px solid #e2e8f0;
    padding: 20px;
    border-radius: 10px;
    background: #fff;
}

.produto h3 {
    color: #172554;
    margin-bottom: 12px;
}

.produto p {
    margin: 9px 0;
    color: #64748b;
}

.produto form {
    margin-top: 15px;
}

.produto form input {
    width: 100%;
    margin: 0 0 10px;
}

.produto button {
    width: 100%;
}

.mensagem {
    background: #dcfce7;
    color: #166534;
    padding: 14px;
    border-radius: 8px;
    margin-bottom: 20px;
}

table {
    width: 100%;
    border-collapse: collapse;
}

th, td {
    padding: 15px;
    text-align: left;
    border-bottom: 1px solid #e2e8f0;
}

th {
    background: #f8fafc;
    color: #475569;
}

@media (max-width: 600px) {
    body {
        padding: 15px;
    }

    form input {
        width: 100%;
        margin: 5px 0;
    }

    .secao {
        padding: 17px;
        overflow-x: auto;
    }
}

/* TELA DE LOGIN */

.pagina-login {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: #e2e8f0;
}

.caixa-login {
    background: white;
    width: 100%;
    max-width: 420px;
    padding: 35px;
    border-radius: 14px;
    box-shadow: 0 5px 25px #00000012;
    text-align: center;
}

.caixa-login h1 {
    color: #172554;
    font-size: 25px;
    margin-bottom: 25px;
}

.caixa-login h2 {
    margin-bottom: 10px;
}

.caixa-login p {
    color: #64748b;
    margin-bottom: 20px;
}

.caixa-login form {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.caixa-login input {
    width: 100%;
    margin: 0;
}

.caixa-login button {
    width: 100%;
}

/* CAMPOS DE SELEÇÃO E LINKS */

.caixa-login select,
.secao select {
    padding: 12px;
    border: 1px solid #cbd5e1;
    border-radius: 7px;
    font-size: 14px;
    margin: 5px;
}

.secao a {
    display: inline-block;
    color: #2563eb;
    margin: 8px 0;
    text-decoration: none;
}

.secao a:hover {
    text-decoration: underline;
}




8. Organização final dos arquivos
cantina2

 app.py

 cantina.db

 templates

- index.html
- login.html
- painel.html
- usuarios.html

 static

- style.css
