# formulario-cadastro-html
Formulário de cadastro desenvolvido com HTML5.


<!DOCTYPE html>
<html lang="pt-BR">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Formulário de cadastro</title>
</head>

<body>

  <h1>Formulário de cadastro</h1>

  <form action="#" method="post" enctype="multipart/form-data">

    <fieldset>
      <legend>Dados pessoais</legend>

      <p>
        <label for="nome">Nome completo:</label><br>
        <input type="text" id="nome" name="nome" required>
      </p>

      <p>
        <label for="nascimento">Data de nascimento:</label><br>
        <input type="date" id="nascimento" name="nascimento">
      </p>

      <p>
        Sexo:<br>

        <input type="radio" id="fem" name="sexo" value="feminino">
        <label for="fem">Feminino</label>

        <input type="radio" id="masc" name="sexo" value="masculino">
        <label for="masc">Masculino</label>

        <input type="radio" id="outro" name="sexo" value="outro">
        <label for="outro">Outro</label>
      </p>

      <p>
        <label for="cpf">CPF:</label><br>
        <input type="text" id="cpf" name="cpf"
          placeholder="000.000.000-00" maxlength="14">
      </p>

    </fieldset>

    <fieldset>
      <legend>Características físicas</legend>

      <p>
        <label for="altura">Altura (cm):</label><br>
        <input type="number" id="altura" name="altura"
          min="30" max="250">
      </p>

      <p>
        <label for="peso">Peso (kg):</label><br>
        <input type="number" id="peso" name="peso"
          min="1" max="500" step="0.1">
      </p>

      <p>
        <label for="cor">Cor preferida:</label><br>
        <input type="color" id="cor" name="cor" value="#3366cc">
      </p>

      <p>
        <label for="pele">Cor/raça:</label><br>

        <select id="pele" name="pele">
          <option value="">Selecione</option>
          <option value="branca">Branca</option>
          <option value="preta">Preta</option>
          <option value="parda">Parda</option>
          <option value="amarela">Amarela</option>
          <option value="indigena">Indígena</option>
        </select>
      </p>

    </fieldset>

    <fieldset>
      <legend>Contato</legend>

      <p>
        <label for="email">E-mail:</label><br>
        <input type="email" id="email" name="email" required>
      </p>

      <p>
        <label for="telefone">Telefone:</label><br>
        <input type="tel" id="telefone" name="telefone"
          placeholder="(61) 90000-0000">
      </p>

      <p>
        <label for="endereco">Endereço:</label><br>
        <input type="text" id="endereco" name="endereco">
      </p>

      <p>
        <label for="cidade">Cidade:</label><br>
        <input type="text" id="cidade" name="cidade">
      </p>

      <p>
        <label for="estado">Estado:</label><br>

        <select id="estado" name="estado">
          <option value="">Selecione</option>
          <option value="DF">Distrito Federal</option>
          <option value="GO">Goiás</option>
          <option value="MG">Minas Gerais</option>
          <option value="SP">São Paulo</option>
          <option value="RJ">Rio de Janeiro</option>
        </select>
      </p>

    </fieldset>

    <fieldset>
      <legend>Outras informações</legend>

      <p>
        Interesses:<br>

        <input type="checkbox" id="leitura"
          name="interesses[]" value="leitura">
        <label for="leitura">Leitura</label>

        <input type="checkbox" id="esportes"
          name="interesses[]" value="esportes">
        <label for="esportes">Esportes</label>

        <input type="checkbox" id="musica"
          name="interesses[]" value="musica">
        <label for="musica">Música</label>
      </p>

      <p>
        <label for="foto">Foto:</label><br>
        <input type="file" id="foto" name="foto" accept="image/*">
      </p>

      <p>
        <label for="obs">Observações:</label><br>
        <textarea id="obs" name="obs" rows="4" cols="40"></textarea>
      </p>

      <p>
        <label for="mensagem">Mensagem:</label><br>
        <textarea id="mensagem" name="mensagem"
          rows="5" cols="50"></textarea>
      </p>

      <p>
        <input type="checkbox" id="termos" name="termos" required>
        <label for="termos">Li e aceito os termos</label>
      </p>

    </fieldset>

    <p>
      <button type="submit">Enviar</button>
      <button type="reset">Limpar</button>
    </p>

  </form>

</body>
</html>

