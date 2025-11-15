<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Location Motopump - 10$ / jour</title>
  <style>
    body{font-family:Arial, sans-serif; background:#f4f4f4; margin:0; padding:0;}
    .container{max-width:600px; margin:25px auto; background:#fff; padding:20px; border-radius:10px; box-shadow:0 0 10px rgba(0,0,0,0.1);}
    h1{text-align:center;}
    label{font-weight:bold; display:block; margin-top:10px;}
    input{width:100%; padding:10px; margin-top:5px; border-radius:5px; border:1px solid #ccc;}
    button{width:100%; background:#008000; padding:12px; margin-top:15px; color:white; border:none; border-radius:5px; font-size:16px; cursor:pointer;}
    .total{margin-top:15px; font-size:18px; font-weight:bold;}
  </style>
</head>
<body>
  <div class="container">
    <h1>Location Motopump<br>10$ / jour</h1>

    <label>Nom du client</label>
    <input type="text" id="name" placeholder="Ex: Tshiloba" required />

    <label>Numéro du client</label>
    <input type="text" id="clientPhone" placeholder="243XXXXXXXXX" required />

    <label>Date début</label>
    <input type="date" id="start" />

    <label>Date fin</label>
    <input type="date" id="end" />

    <label>Nombre de jours</label>
    <input type="number" id="days" readonly />

    <div class="total">Montant total : <span id="total">0 $</span></div>

    <button onclick="sendWhatsApp()">Envoyer sur WhatsApp</button>
  </div>

<script>
  const price = 10;
  const ownerPhone = "243860390294";

  const start = document.getElementById('start');
  const end = document.getElementById('end');
  const days = document.getElementById('days');
  const total = document.getElementById('total');

  function calc(){
    if(start.value && end.value){
      let s = new Date(start.value);
      let e = new Date(end.value);
      let diff = (e - s) / (1000*60*60*24) + 1;
      if(diff > 0){
        days.value = diff;
        total.textContent = (diff * price) + " $";
      }
    }
  }

  start.addEventListener('change', calc);
  end.addEventListener('change', calc);

  function sendWhatsApp(){
    let name = document.getElementById('name').value;
    let phone = document.getElementById('clientPhone').value;
    let d = days.value;
    let t = d * price;

    if(!name || !phone || !start.value || !end.value){
      alert("Veuillez remplir toutes les informations.");
      return;
    }

    let msg = `Nouvelle demande de location Motopump:%0A`+
              `Nom: ${name}%0A`+
              `Téléphone: ${phone}%0A`+
              `Début: ${start.value}%0A`+
              `Fin: ${end.value}%0A`+
              `Jours: ${d}%0A`+
              `Total: ${t} $`;

    window.open(`https://wa.me/${ownerPhone}?text=${msg}`, '_blank');
  }
</script>
</body>
</html>
