# at02
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Recomendador de Equipamentos de Rede</title>
</head>
<body>

    <h1>Recomendador de Equipamentos de Rede</h1>

    <form action="recomenda_equipamento.php" method="POST">
        <label for="ambiente">Tamanho do Ambiente:</label>

        <select name="ambiente" id="ambiente" required>
            <option value="">-- Selecione --</option>
            <option value="residencial">Casa / Apartamento</option>
            <option value="pequeno_escritorio">Pequeno Escritório</option>
            <option value="data_center">Data Center Corporativo</option>
        </select>

        <br><br>

        <button type="submit">Ver Recomendação</button>
    </form>

</body>
</html>


<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Resultado da Recomendação</title>
</head>
<body>

    <h1>Recomendação da ConectaJá</h1>

    <?php

    $ambiente = $_POST['ambiente'];

    switch ($ambiente) {

        case "residencial":
            echo "<h2>Residencial</h2>";
            echo "<p><strong>Equipamento Indicado:</strong> Roteador Wireless (SOHO).</p>";
            echo "<p>Para ambientes residenciais, um roteador Wi-Fi padrão é suficiente para conectar smartphones, TVs e notebooks.</p>";
            break;

        case "pequeno_escritorio":
            echo "<h2>Pequeno Escritório</h2>";
            echo "<p><strong>Equipamento Indicado:</strong> Switch Gerenciável de 24 Portas.</p>";
            echo "<p>Para um escritório, recomendamos o uso de um Switch para conectar os computadores via cabo, garantindo estabilidade e segurança na rede local (LAN).</p>";
            break;

        case "data_center":
            echo "<h2>Data Center</h2>";
            echo "<p><strong>Equipamento Indicado:</strong> Roteador de Borda e Switch Layer 3.</p>";
            echo "<p>Para Data Centers, é necessária uma infraestrutura robusta com equipamentos de alta capacidade para lidar com grande tráfego de dados e roteamento avançado.</p>";
            break;

        default:
            echo "<h2>Erro</h2>";
            echo "<p>Ambiente não reconhecido em nosso banco de dados.</p>";
    }

    ?>

    <br>
    <a href="index.html">Voltar</a>

</body>
</html>
