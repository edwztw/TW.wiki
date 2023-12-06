# Projeto Web - Aplicação JavaScript com Servlet

![TICKET-20231203-232033](https://github.com/edwztw/TW/assets/107020621/d95a0181-6bbb-44fd-b2bf-af76f4371a7f)

| **Ticket Wave** |     |
| --- | --- |
| **Requisitos básicos do projeto** | *   Utilizar o servidor Apache TomCat no Eclipse;<br>    <br>*   Utilizar Servlet;<br>    <br>*   Utilizar JQuery e Ajax;<br>    <br>*   Realizar conexões com o banco de dados (SQL);<br>    <br>*   Utilizar ao menos uma API |
| **Proposta básica** | *   Plataforma que apresenta um catálogo de filmes, com tópicos de discussão e uma timeline similar ao Tumblr para apresentar conteúdos relacionados ao filme selecionado |
| **Páginas projetadas** | *   Homepage;<br>    <br>*   Página de cadastro;<br>    <br>*   Página de login;<br>    <br>*   Página de perfil do usuário;<br>    <br>*   Página de configurações do usuário;<br>    <br>*   Página do feed dos filmes;<br>    <br>    *   O administrador deve ter opções adicionais para o CRUD completo de cada item;<br>        <br>*   Página do tópico de discussão dos filmes<br>    <br>    *   O administrador deve ter opções adicionais para o CRUD completo de cada item; |
| **Especificidades do administrador** | *   Página com a lista de usuários e opções administrativas (CRUD completo);<br>    <br>*   Página com a lista de filmes disponíveis e opções administrativas (CRUD completo) |

* * *


## 1\. Exemplo de validação na criação de usuário usando os requisitos do projeto

### \- Estrutura do projeto:

![](https://edwz.atlassian.net/wiki/images/icons/grey_arrow_down.png)Estrutura

```
exemploAjax/
|   .classpath
|   .project
|   
+---.settings
|       .jsdtscope
|       org.eclipse.core.resources.prefs
|       org.eclipse.jdt.core.prefs
|       org.eclipse.wst.common.component
|       org.eclipse.wst.common.project.facet.core.xml
|       org.eclipse.wst.jsdt.ui.superType.container
|       org.eclipse.wst.jsdt.ui.superType.name
|       
+---build
|   \\---classes
|       |   ExemploRecebedor.class
|       |   
|       +---controls
|       |       CtrlUsuario.class
|       |       
|       +---database
|       |       DBConnection.class
|       |       DBQuery.class
|       |       
|       +---mail
|       |       SendMail$1.class
|       |       SendMail.class
|       |       
|       +---models
|       |       Usuario.class
|       |       
|       \\---multitools
|               JsonUtilities.class
|               Utilities.class
|               
\\---src
    \\---main
        +---java
        |   |   ExemploRecebedor.java
        |   |   
        |   +---controls
        |   |       CtrlUsuario.java
        |   |       
        |   +---database
        |   |       DBConnection.java
        |   |       DBQuery.java
        |   |       
        |   +---mail
        |   |       SendMail.java
        |   |       
        |   +---models
        |   |       Usuario.java
        |   |       
        |   \\---multitools
        |           JsonUtilities.java
        |           Utilities.java
        |           
        \\---webapp
            |   formulario.jsp
            |   formulario4Servlet.jsp
            |   respondedor.jsp
            |   
            +---css
            |       bootstrap.min.css
            |       
            +---js
            |       bootstrap.bundle.min.js
            |       jquery.min.js
            |       
            +---lib
            |   +---classes
            |   |   +---database
            |   |   |       DBConnection.java
            |   |   |       DBQuery.java
            |   |   |       
            |   |   +---mail
            |   |   |       SendMail.java
            |   |   |       
            |   |   \\---multitools
            |   |           JsonUtilities.java
            |   |           Utilities.java
            |   |           
            |   \\---libs
            |           activation.jar
            |           gson-2.8.6-javadoc.jar
            |           gson-2.8.6.jar
            |           mail.jar
            |           mysql-connector-java-5.1.34-bin.jar
            |           mysql-connector-java-8.0.17.jar
            |           
            +---META-INF
            |       MANIFEST.MF
            |       
            \\---WEB-INF
                \\---lib
                        activation.jar
                        gson-2.8.6-javadoc.jar
                        gson-2.8.6.jar
                        mail.jar
                        mysql-connector-java-5.1.34-bin.jar
                        mysql-connector-java-8.0.17.jar
```

### \- ExemploRecebedor.java:

![](https://edwz.atlassian.net/wiki/images/icons/grey_arrow_down.png)ExemploRecebedor.java

```
import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/Respondedor")
public class ExemploRecebedor extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    public ExemploRecebedor() {
        super();

    }

	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		PrintWriter out = response.getWriter();
		
		String email = request.getParameter("email"); // $\_REQUEST\["email"\]
		String senha = request.getParameter("pswd");  // $\_REQUEST\["pswd"\]

		String outJson = "{\\"method\\":\\""+ "GET" +"\\", \\"email\\":\\"" + email + "\\", \\"senha\\": \\"" + senha + "\\"}";
		
		out.write(outJson);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

		PrintWriter out = response.getWriter();
	
		String email = request.getParameter("email"); // $\_REQUEST\["email"\]
		String senha = request.getParameter("pswd");  // $\_REQUEST\["pswd"\]

		String outJson = "{\\"method\\":\\""+ "POST" +"\\", \\"email\\":\\"" + email + "\\", \\"senha\\": \\"" + senha + "\\"}";
		
		out.write(outJson);
	}
	
	protected void doPut(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		PrintWriter out = response.getWriter();
		
		String email = request.getParameter("email"); // $\_REQUEST\["email"\]
		String senha = request.getParameter("pswd");  // $\_REQUEST\["pswd"\]

		String outJson = "{\\"method\\":\\""+ "PUT" +"\\", \\"email\\":\\"" + email + "\\", \\"senha\\": \\"" + senha + "\\"}";
		
		out.write(outJson);		
	}

	protected void doDelete(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		PrintWriter out = response.getWriter();
		
		String email = request.getParameter("email"); // $\_REQUEST\["email"\]
		String senha = request.getParameter("pswd");  // $\_REQUEST\["pswd"\]

		String outJson = "{\\"method\\":\\""+ "DELETE" +"\\", \\"email\\":\\"" + email + "\\", \\"senha\\": \\"" + senha + "\\"}";
		
		out.write(outJson);
	}


}
```

### \- CtrlUsuario.java:

![](https://edwz.atlassian.net/wiki/images/icons/grey_arrow_down.png)CtrlUsuario.java

```
package controls;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.google.gson.Gson;

import models.Usuario;

/\*\*
 \* Servlet implementation class CtrlUsuario
 \*/
@WebServlet("/usuario")
public class CtrlUsuario extends HttpServlet {
	private static final long serialVersionUID = 1L;

    public CtrlUsuario() {
        super();
    }

	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	
		
	}


	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

		PrintWriter out = response.getWriter();
		String action = request.getParameter("action");
		
		switch (action) {
		case "login": {
			String email 	= request.getParameter("email");
			String senha 	= request.getParameter("pswd");
			Usuario usuario = new Usuario().checkLogin(email, senha);
			if( usuario != null ) {
				request.getSession().setAttribute("idUsuario", usuario.getIdUsuario() );
				request.getSession().setAttribute("email", usuario.getEmail() );
				request.getSession().setAttribute("nome", usuario.getNome() );
				request.getSession().setAttribute("idNivelUsuario", usuario.getIdNivelUsuario());
				usuario.setSenha("");
			} else{
				usuario = new Usuario(0, "", "", 0, "", "", "", "", "", "", "", "", "", "");
				request.getSession().invalidate();
			}
			String outJson = usuario.toJson();
			out.write( outJson ) ;
		} break;
		case "save": {
			String idUsuario= request.getParameter("idUsuario");
			String email 	= request.getParameter("email");
			String senha 	= request.getParameter("senha");
			String idNivelUsuario = request.getParameter("idNivelUsuario");
			String nome 	= request.getParameter("nome");
			String cpf 		= request.getParameter("cpf");
			String endereco = request.getParameter("endereco");
			String bairro 	= request.getParameter("bairro");
			String cidade 	= request.getParameter("cidade");
			String uf 		= request.getParameter("uf");
			String cep 		= request.getParameter("cep");
			String telefone = request.getParameter("telefone");
			String foto 	= request.getParameter("foto");
			String ativo 	= request.getParameter("ativo");
			Usuario usuario = new Usuario(0, email, senha, 1, nome, cpf, endereco, bairro, cidade, uf, cep, telefone, foto, ativo);
			usuario.save();
			
		} break;
		default:
			throw new IllegalArgumentException("Unexpected value: " + action);
		}
	}

}
```

### \- formulario4Servlet.jsp:

![](https://edwz.atlassian.net/wiki/images/icons/grey_arrow_down.png)formulario4Servlet.jsp

```
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html lang="en">
<head>
  	<title> Bootstrap Example </title>
  	<meta charset="utf-8">
  	<meta name="viewport" content="width=device-width, initial-scale=1">
  	
  	<link href="css/bootstrap.min.css" rel="stylesheet">
  	<script src="js/jquery.min.js"></script>
  	<script src="js/bootstrap.bundle.min.js"></script>

</head>
<body>
<div class="container mt-3">
  <h2>Login</h2>
  <form id="frmLogin">
    <div class="mb-3 mt-3">
      <label for="email">Email:</label>
      <input type="email" class="form-control" id="email" placeholder="Enter email" name="email">
    </div>
    <div class="mb-3">
      <label for="pwd">Password:</label>
      <input type="password" class="form-control" id="pwd" placeholder="Enter password" name="pswd">
    </div>
    <div class="form-check mb-3">
      <label class="form-check-label">
        <input class="form-check-input" type="checkbox" name="remember"> Remember me
      </label>
    </div>
    <button type="submit" class="btn btn-primary">Enviar</button>
  </form>
  <div id="msg">
  
  </div>
</div>

<script type="text/javascript">

	$(document).ready(function(){
		$("#frmLogin").on("submit", function(event){
			event.preventDefault();
			var requestUrl = "Respondedor";
			var dataForm = $("#frmLogin").serialize();
			
			$.ajax({
				url		: requestUrl,
				method	: "POST", 
				data	: dataForm,
				dataType: "json" 
			}).fail(function(){
				alert("Falhou!");
            }).done(function(data){
            	alert(JSON.stringify( data ));
            });
				 
			
			
			
			
			$.post( url, dataForm, function(data, status) {
					alert( "HTTP RESPONSE: "+ JSON.stringify( data )); //+ email:"+ data.email + "  \\n senha:  " + data.senha);
					$("#msg").html( data.email + ", "+data.senha );
			}, "json");
		});
	});
</script>
</body>
</html>
```

* * *

## 2\. Desenvolvimento do projeto

Página do projeto no GitHub: [https://github.com/edwztw/TW/tree/main](https://github.com/edwztw/TW/tree/main)

### 2.1. Banco de dados do projeto

```
\-- Criação do banco de dados
CREATE DATABASE IF NOT EXISTS ticket\_wave;

-- Uso do banco de dados
USE ticket\_wave;

-- Tabela de usuários
CREATE TABLE IF NOT EXISTS usuarios (
    id INT AUTO\_INCREMENT PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    nome\_usuario VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL UNIQUE,
    senha VARCHAR(255) NOT NULL
);

-- Tabela de filmes
CREATE TABLE IF NOT EXISTS filmes (
    id INT AUTO\_INCREMENT PRIMARY KEY,
    nome\_filme VARCHAR(255) NOT NULL,
    nota\_filme DECIMAL(3, 1),
    data\_lancamento DATE,
    genero\_filme VARCHAR(50)
);

-- Tabela de posts
CREATE TABLE IF NOT EXISTS posts (
    id INT AUTO\_INCREMENT PRIMARY KEY,
    titulo\_post VARCHAR(255) NOT NULL,
    conteudo\_texto VARCHAR(1000),
    conteudo\_imagem VARCHAR(255),
    data\_post DATE,
    numero\_likes INT,
    id\_autor INT,
    id\_filme INT,
    FOREIGN KEY (id\_autor) REFERENCES usuarios(id),
    FOREIGN KEY (id\_filme) REFERENCES filmes(id)
);

-- Tabela de tópicos (comentários)
CREATE TABLE IF NOT EXISTS topicos (
    id INT AUTO\_INCREMENT PRIMARY KEY,
    conteudo\_comentario VARCHAR(1000) NOT NULL,
    id\_autor INT,
    id\_filme INT,
    FOREIGN KEY (id\_autor) REFERENCES usuarios(id),
    FOREIGN KEY (id\_filme) REFERENCES filmes(id)
);

```

### 2.1.1. Diagrama EER

![test](https://github.com/edwztw/TW/assets/107020621/740a199d-0e65-438c-9e16-c84955900074)

### 2.2. Estrutura de controle de usuário:

Para o controle de usuário são utilizados os seguintes arquivos/códigos:

#### UsuarioDAO.java

Nesse model, controla-se a comunicação com o banco de dados, com os métodos adequados para a criação e autenticação dos usuários em nossa aplicação

![](https://edwz.atlassian.net/wiki/images/icons/grey_arrow_down.png)models.UsuarioDAO.java

```
package models;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import database.ConexaoBanco;
import database.DBQuery;

public class UsuarioDAO extends Usuario {
	
	public UsuarioDAO(int id, String nome, String nome\_usuario, String email, String senha) {
		this.setIdUsuario(id);
		this.setNome(nome);
		this.setNomeDeUsuario(nome\_usuario);
		this.setEmail(email);
		this.setSenha(senha);
	}
	
	public UsuarioDAO(String nome\_usuario, String senha) {
		this.setNomeDeUsuario(nome\_usuario);
		this.setSenha(senha);
	}

	private static final String OBTENHA\_USUARIO\_POR\_NOME\_USUARIO = "SELECT \* FROM usuarios WHERE nome\_usuario = ?";
	private static final String AUTENTICAR\_USUARIO = "SELECT \* FROM usuarios WHERE nome\_usuario = ? AND senha = ?";
	private static final String CRIAR\_USUARIO = "INSERT INTO usuarios (nome, nome\_usuario, email, senha) VALUES ('John Doe', 'john\_doe', 'john.doe@example.com', 'randompassword');";

	public void inserirUsuario() {
		this.save();
	}

	public Usuario obterUsuarioPorNomeUsuario(String nomeUsuario) {
		try (Connection conexao = ConexaoBanco.obterConexao();
				PreparedStatement pstmt = conexao.prepareStatement(OBTENHA\_USUARIO\_POR\_NOME\_USUARIO)) {

			pstmt.setString(1, nomeUsuario);

			try (ResultSet rs = pstmt.executeQuery()) {
				if (rs.next()) {
					return mapearUsuario(rs);
				}
			}

		} catch (SQLException e) {
			e.printStackTrace(); // Trate a exceção adequadamente no seu código real
		}

		return null;
	}

	public boolean autenticarUsuario(String nomeUsuario, String senha) {
        DBQuery dbQuery = new DBQuery();

        try {
            String\[\] values = {nomeUsuario, senha};
            ResultSet rs = dbQuery.query(AUTENTICAR\_USUARIO, values);

            return rs.next();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return false;
    }
	
	public boolean criarUsuario(String id, String nome, String nomeUsuario, String email, String senha) {
		String fieldsName = "id,nome,nome\_usuario,email,senha";
        DBQuery dbQuery = new DBQuery("usuarios", fieldsName, "id");
        String\[\] values = {id, nome, nomeUsuario, email, senha};
        if(dbQuery.insert(values) == 1) {
        	return true;
        }else {
        	return false;
        }
    }

	private Usuario mapearUsuario(ResultSet rs) throws SQLException {
		Usuario usuario = new Usuario();
		usuario.setIdUsuario(rs.getInt("id"));
		usuario.setNome(rs.getString("nome"));
		usuario.setNomeDeUsuario(rs.getString("nome\_usuario"));
		usuario.setEmail(rs.getString("email"));
		usuario.setSenha(rs.getString("senha"));
		return usuario;
	}
}




```

#### LoginServlet.java e RegisterServlet.java

Nesses servlets recebemos dos arquivos .jsp (frontend da aplicação) os itens dos formulários de login e cadastro e, só então, enviamos ao model que controla a comunicação com o BD.

![](https://edwz.atlassian.net/wiki/images/icons/grey_arrow_down.png)LoginServlet.java

```
import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import models.UsuarioDAO;

@WebServlet("/login")
public class LoginServlet extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
    	String nome = request.getParameter("nome");
        String nomeUsuario = request.getParameter("nomeUsuario");
        String email = request.getParameter("email");
        String senha = request.getParameter("senha");

        // Autenticação do usuário
        if (autenticarUsuario(nomeUsuario, senha)) {
            response.getWriter().write("Autenticação bem sucedida");
        } else {
            response.getWriter().write("Falha na autenticação");
        }
    }

    private boolean autenticarUsuario(String nomeUsuario, String senha) {
	    UsuarioDAO usuario = new UsuarioDAO(nomeUsuario, senha);
	    if(usuario.autenticarUsuario(nomeUsuario, senha)) {
	    	return true;
	    }
	    else {
	    	return false;
	    }
    }
}

```

![](https://edwz.atlassian.net/wiki/images/icons/grey_arrow_down.png)RegisterServlet.java

```
import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import models.UsuarioDAO;

@WebServlet("/register")
public class RegisterServlet extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
    	String nome = request.getParameter("nome");
        String nomeUsuario = request.getParameter("nomeUsuario");
        String email = request.getParameter("email");
        String senha = request.getParameter("senha");

        if (criarUsuario(nome, nomeUsuario, email, senha)) {
            response.getWriter().write("Usuário criado com sucesso");
        } else {
            response.getWriter().write("Falha na criação do usuário");
        }
    }
    
    private boolean criarUsuario(String nome, String nomeUsuario, String email, String senha) {
	    UsuarioDAO usuario = new UsuarioDAO(0, nome, nomeUsuario, email, senha);
	    if(usuario.criarUsuario("0", nome, nomeUsuario, email, senha)) {
	    	return true;
	    }
	    else {
	    	return false;
	    }
    }
}

```

#### Login.jsp e cadastro.jsp

Esses são os componentes que geram o frontend da nossa aplicação. Neles temos o componente AJAX que faz a comunicação com os nossos controllers, os servlets.

![](https://edwz.atlassian.net/wiki/images/icons/grey_arrow_down.png)Login.jsp

```
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Login</title>
    <!-- Adicione os links do Bootstrap CSS e do jQuery -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css">
    <script src="https://code.jquery.com/jquery-3.6.4.min.js"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js"></script>
</head>
<body>
    <div class="container mt-5">
        <form id="loginForm">
            <div class="form-group">
                <label for="nomeUsuario">Nome de Usuário:</label>
                <input type="text" class="form-control" id="nomeUsuario" name="nomeUsuario" required>
            </div>

            <div class="form-group">
                <label for="senha">Senha:</label>
                <input type="password" class="form-control" id="senha" name="senha" required>
            </div>

            <button type="button" class="btn btn-primary" onclick="autenticarUsuario()">Login</button>
        </form>
    </div>

    <script>
        function autenticarUsuario() {
            var nomeUsuario = $("#nomeUsuario").val();
            var senha = $("#senha").val();

            $.ajax({
                type: "POST",
                url: "login",
                data: { nomeUsuario: nomeUsuario, senha: senha },
                success: function(response) {
                    alert(response);
                    // Redirecione ou atualize a página conforme necessário
                },
                error: function(error) {
                    alert("Erro na requisição AJAX");
                }
            });
        }
    </script>
</body>
</html>

```

![](https://edwz.atlassian.net/wiki/images/icons/grey_arrow_down.png)cadastro.jsp

```
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <meta charset="UTF-8">
    <title>Cadastro de Usuário</title>
    <!-- Adicione os links do Bootstrap CSS e do jQuery -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css">
    <script src="https://code.jquery.com/jquery-3.6.4.min.js"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js"></script>
</head>
<body>
    <div class="container mt-5">
        <h2>Cadastro de Usuário</h2>
        <form id="cadastroForm">
            <div class="form-group">
                <label for="nome">Nome:</label>
                <input type="text" class="form-control" id="nome" name="nome" required>
            </div>

            <div class="form-group">
                <label for="nomeUsuario">Nome de Usuário:</label>
                <input type="text" class="form-control" id="nomeUsuario" name="nomeUsuario" required>
            </div>

            <div class="form-group">
                <label for="email">E-mail:</label>
                <input type="email" class="form-control" id="email" name="email" required>
            </div>

            <div class="form-group">
                <label for="senha">Senha:</label>
                <input type="password" class="form-control" id="senha" name="senha" required>
            </div>

            <button type="button" class="btn btn-primary" onclick="cadastrarUsuario()">Cadastrar</button>
        </form>

        <div id="resultadoCadastro"></div>
    </div>

    <script>
        function cadastrarUsuario() {
            var nome = $("#nome").val();
            var nomeUsuario = $("#nomeUsuario").val();
            var email = $("#email").val();
            var senha = $("#senha").val();

            $.ajax({
                type: "POST",
                url: "register",
                data: { nome: nome, nomeUsuario: nomeUsuario, email: email, senha: senha },
                success: function(response) {
                    $("#resultadoCadastro").html(response);
                    // Pode adicionar redirecionamento ou outras ações aqui
                },
                error: function(error) {
                    alert("Erro na requisição AJAX");
                }
            });
        }
    </script>
</body>
</html>

```

### 2.3. Estrutura de comunicação com a API de filmes:

Na nossa aplicação, utilizamos uma API gratuita que permite obter dados de diversos filmes. Dessa forma, não é necessário armazenarmos previamente os dados de cada filme que trabalhamos, apenas registrá-los a partir do momento em que se inicia uma cadeia de posts e tópicos sobre ele. Dessa forma, nossa plataforma se torna mais eficiente e deixa de depender de um catálogo inserido manualmente.

A API que estamos utilizado é a The Movie DB (TMDB API), que é acessível a partir da geração de um token para cada usuário. Para mais informações detalhadas, consultar [https://developer.themoviedb.org/reference/intro/getting-started](https://developer.themoviedb.org/reference/intro/getting-started) .

Até o momento, temos três tipos de listagem de filmes: A partir do ID registrado na plataforma TMDB; a partir do nome do filme (que retorna uma lista com os filmes relacionados); e, por fim, uma listagem dos filmes lançados recentemente. As requisições à API são feitas através de um componente AJAX em nossas páginas.

![](https://edwz.atlassian.net/wiki/images/icons/grey_arrow_down.png)filmesRecentes.jsp

```
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <title>Recently Released Movies</title>
    <link href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" rel="stylesheet">
    <script src="https://code.jquery.com/jquery-3.6.4.min.js"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/js/bootstrap.min.js"></script>
</head>
<body>

    <div class="container mt-5">
        <h2 class="mb-4">Recently Released Movies</h2>

        <div id="recentMovies" class="card-columns">
            <!-- Recently released movies with images will be displayed here -->
        </div>
    </div>

    <script>
        $(document).ready(function () {
            getRecentMovies();
        });

        function getRecentMovies() {
            $.ajax({
                url: "https://api.themoviedb.org/3/movie/now\_playing?language=pt-BR",
                data: {
                    api\_key: "db2e1996e8f3cccdec769dce7aa8211d"
                },
                success: function (result) {
                    displayRecentMovies(result.results);
                },
                error: function (error) {
                    console.log("Error fetching recently released movies: ", error);
                }
            });
        }

        function displayRecentMovies(movies) {
            var recentMoviesDiv = $("#recentMovies");
            recentMoviesDiv.empty();

            $.each(movies, function (index, movie) {
                var card = $("<div class='card'>");
                var imgSrc = "https://image.tmdb.org/t/p/w500" + movie.poster\_path;

                var cardImg = $("<img class='card-img-top' alt='" + movie.title + "' src='" + imgSrc + "'>");
                var cardBody = $("<div class='card-body'>");

                cardBody.append("<h5 class='card-title'>" + movie.title + "</h5>");
                cardBody.append("<p class='card-text'><strong>Overview:</strong> " + movie.overview + "</p>");
                cardBody.append("<p class='card-text'><strong>Rating:</strong> " + movie.vote\_average + "</p>");

                card.append(cardImg);
                card.append(cardBody);
                recentMoviesDiv.append(card);
            });

            recentMoviesDiv.show();
        }
    </script>

</body>
</html>

```

![](https://edwz.atlassian.net/wiki/images/icons/grey_arrow_down.png)buscaPorId.jsp

```
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <title>Movie Details</title>
    <link href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" rel="stylesheet">
    <script src="https://code.jquery.com/jquery-3.6.4.min.js"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/js/bootstrap.min.js"></script>
</head>
<body>

    <div class="container mt-5">
        <h2 class="mb-4">Movie Details</h2>

        <form class="form-inline mb-4">
            <label class="mr-2" for="movieId">Enter Movie ID:</label>
            <input type="text" class="form-control mr-2" id="movieId" name="movieId" required>
            <button type="button" class="btn btn-primary" onclick="getMovieDetails()">Get Details</button>
        </form>

        <div id="movieDetails" class="card">
            <!-- Movie details will be displayed here -->
            <div class="card-body">
                <h3 class="card-title"></h3>
                <p class="card-text"></p>
                <p class="card-text"></p>
            </div>
        </div>
    </div>

    <script>
        function getMovieDetails() {
            var movieId = document.getElementById("movieId").value;

            $.ajax({
                url: "https://api.themoviedb.org/3/movie/" + movieId + "?language=pt-BR",
                data: {
                    api\_key: "db2e1996e8f3cccdec769dce7aa8211d"
                },
                success: function (result) {
                    displayMovieDetails(result);
                },
                error: function (error) {
                    console.log("Error fetching movie details: ", error);
                }
            });
        }

        function displayMovieDetails(movie) {
            var detailsDiv = $("#movieDetails");
            detailsDiv.find(".card-title").text(movie.title);
            detailsDiv.find(".card-text:eq(0)").html("<strong>Description:</strong> " + movie.overview);
            detailsDiv.find(".card-text:eq(1)").html("<strong>Rating:</strong> " + movie.vote\_average);
            detailsDiv.show();
        }
    </script>

</body>
</html>

```

![](https://edwz.atlassian.net/wiki/images/icons/grey_arrow_down.png)buscaPorTitulo.jsp

```
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <title>Movie Search</title>
    <link href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" rel="stylesheet">
    <script src="https://code.jquery.com/jquery-3.6.4.min.js"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/js/bootstrap.min.js"></script>
</head>
<body>

    <div class="container mt-5">
        <h2 class="mb-4">Movie Search</h2>

        <form class="form-inline mb-4">
            <label class="mr-2" for="movieName">Enter Movie Name:</label>
            <input type="text" class="form-control mr-2" id="movieName" name="movieName" required>
            <button type="button" class="btn btn-primary" onclick="searchMovies()">Search</button>
        </form>

        <div id="movieList" class="card-columns">
            <!-- Movie list will be displayed here -->
        </div>
    </div>

    <script>
        function searchMovies() {
            var movieName = document.getElementById("movieName").value;

            $.ajax({
                url: "https://api.themoviedb.org/3/search/movie?language=pt-BR",
                data: {
                    api\_key: "db2e1996e8f3cccdec769dce7aa8211d",
                    query: movieName
                },
                success: function (result) {
                    displayMovieList(result.results);
                },
                error: function (error) {
                    console.log("Error fetching movie list: ", error);
                }
            });
        }

        function displayMovieList(movies) {
            var movieListDiv = $("#movieList");
            movieListDiv.empty();

            $.each(movies, function (index, movie) {
                var card = $("<div class='card'>");
                var cardBody = $("<div class='card-body'>");

                cardBody.append("<h5 class='card-title'>" + movie.title + "</h5>");
                cardBody.append("<p class='card-text'><strong>Overview:</strong> " + movie.overview + "</p>");
                cardBody.append("<p class='card-text'><strong>Rating:</strong> " + movie.vote\_average + "</p>");

                card.append(cardBody);
                movieListDiv.append(card);
            });

            movieListDiv.show();
        }
    </script>

</body>
</html>

```

Para realizar a requisição, nós temos em cada página um bloco de `<script>` com (utilizando como base o `filmesRecentes.jsp`, mas o princípio de funcionamento da API é o mesmo para todos os outros códigos):

| **Funcionamento** | **Código** |
| --- | --- |
| *   Isso garante que o código dentro da função será executado assim que o DOM (Document Object Model) estiver completamente carregado.<br>    <br>*   Dentro desta função, a função `getRecentMovies()` é chamada para buscar os filmes recentes assim que a página estiver pronta. | ```<br>$(document).ready(function () {<br>    getRecentMovies();<br>});<br>``` |
| *   Esta função faz uma requisição AJAX para a API do TMDb para obter os filmes que estão atualmente em exibição.<br>    <br>*   `$.ajax({ ... })` é um método jQuery que realiza uma requisição HTTP assíncrona. Ele aceita um objeto de configuração que contém várias opções, como a URL da requisição, os dados a serem enviados e funções de callback para lidar com o sucesso ou falha da requisição.<br>    <br><br>Para a requisição AJAX:<br><br>*   `url: "https://api.themoviedb.org/3/movie/now_playing?language=pt-BR"`: Especifica a URL da API que fornece a lista de filmes atualmente em exibição.<br>    <br>*   `data: { api_key: "db2e1996e8f3cccdec769dce7aa8211d" }`: Passa os parâmetros necessários para a requisição, como a chave da API para autenticação.<br>    <br>*   `success: function (result) { ... }`: Função de callback que será chamada quando a requisição for bem-sucedida. Ela recebe o resultado da requisição como parâmetro.<br>    <br>*   `error: function (error) { ... }`: Função de callback que será chamada em caso de falha na requisição. Ela recebe um objeto de erro como parâmetro. | ```<br>function getRecentMovies() {<br>    $.ajax({<br>        url: "https://api.themoviedb.org/3/movie/now\_playing?language=pt-BR",<br>        data: {<br>            api\_key: "db2e1996e8f3cccdec769dce7aa8211d"<br>        },<br>        success: function (result) {<br>            displayRecentMovies(result.results);<br>        },<br>        error: function (error) {<br>            console.log("Error fetching recently released movies: ", error);<br>        }<br>    });<br>}<br>``` |
| *   Esta função é responsável por exibir os filmes recentes na página. Ela recebe a lista de filmes como parâmetro.<br>    <br>*   `$("#recentMovies").empty();`: Limpa o conteúdo anterior da div com o ID `recentMovies`.<br>    <br>*   `$.each(movies, function (index, movie) { ... })`: Itera sobre a lista de filmes e executa a função para cada filme.<br>    <br>*   Para cada filme, cria um elemento `div` com a classe `card` e adiciona informações como título, visão geral e avaliação.<br>    <br>*   `recentMoviesDiv.append(card);`: Adiciona cada cartão de filme à div `recentMoviesDiv`.<br>    <br>*   `recentMoviesDiv.show();`: Exibe a div que contém os filmes recentes. | ```<br>function displayRecentMovies(movies) {<br>    var recentMoviesDiv = $("#recentMovies");<br>    recentMoviesDiv.empty();<br><br>    $.each(movies, function (index, movie) {<br>        var card = $("<div class='card'>");<br>        var imgSrc = "https://image.tmdb.org/t/p/w500" + movie.poster\_path;<br><br>        var cardImg = $("<img class='card-img-top' alt='" + movie.title + "' src='" + imgSrc + "'>");<br>        var cardBody = $("<div class='card-body'>");<br><br>        cardBody.append("<h5 class='card-title'>" + movie.title + "</h5>");<br>        cardBody.append("<p class='card-text'><strong>Overview:</strong> " + movie.overview + "</p>");<br>        cardBody.append("<p class='card-text'><strong>Rating:</strong> " + movie.vote\_average + "</p>");<br><br>        card.append(cardImg);<br>        card.append(cardBody);<br>        recentMoviesDiv.append(card);<br>    });<br><br>    recentMoviesDiv.show();<br>}<br>``` |