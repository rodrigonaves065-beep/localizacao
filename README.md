<!DOCTYPE html>
<html>
<head>
  <title>Capturar Localização</title>
</head>
<body>
  <h1>Capturar localização do usuário</h1>
  <button onclick="getLocation()">Enviar minha localização</button>
  <p id="status"></p>

  <script>
    const scriptURL = 'https://script.google.com/macros/s/AKfycbx24FDw2H5b4oScLOAFdOs3hGHYtOj3hbw0ruoR6GQLI-dKZoRUGHepTtadoOUQSxl7/exec';

    function getLocation() {
      const status = document.getElementById('status');
      if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(
          (position) => {
            const data = {
              latitude: position.coords.latitude,
              longitude: position.coords.longitude
            };
            status.textContent = 'Enviando localização...';

            fetch(scriptURL, {
              method: 'POST',
              body: JSON.stringify(data),
              headers: {
                'Content-Type': 'application/json'
              }
            })
            .then(response => response.json())
            .then(responseData => {
              if(responseData.result === 'success') {
                status.textContent = 'Localização enviada com sucesso!';
              } else {
                status.textContent = 'Erro ao enviar localização.';
              }
            })
            .catch(() => {
              status.textContent = 'Erro na conexão.';
            });
          },
          (error) => {
            status.textContent = 'Erro ao obter localização: ' + error.message;
          }
        );
      } else {
        status.textContent = 'Geolocalização não suportada pelo navegador.';
      }
    }
  </script>
</body>
</html>
