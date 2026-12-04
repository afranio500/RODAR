
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RODAR - Mobilidade Urbana</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f2f5f9;color:#172033}
header{background:#0755b8;color:white;text-align:center;padding:24px}
header h1{font-size:32px;margin:0}
header p{margin:7px 0 0}
main{max-width:480px;margin:20px auto;padding:18px}
.card{background:white;padding:20px;border-radius:14px;box-shadow:0 3px 12px #0001}
label{display:block;font-weight:bold;margin:15px 0 7px}
input{width:100%;padding:14px;border:1px solid #ccd3df;border-radius:8px;font-size:16px}
button{width:100%;padding:15px;border:0;border-radius:9px;background:#0755b8;color:white;font-size:16px;font-weight:bold;margin-top:14px}
.secondary{background:#e8eef8;color:#0755b8}
.price{font-size:28px;font-weight:bold;color:#0755b8;text-align:center;margin:20px}
.note{text-align:center;font-size:13px;color:#687386}
</style>
</head>
<body>
<header>
<h1>RODAR</h1>
<p>Mobilidade urbana inteligente</p>
</header>
<main>
<div class="card">
<h2>Solicitar corrida</h2>

<label>Local de partida</label>
<input id="origem" placeholder="Digite o endereço de partida">

<button class="secondary" onclick="gps()">Usar minha localização atual</button>

<label>Destino</label>
<input id="destino" placeholder="Digite o endereço de destino">

<button onclick="calcular()">Calcular valor da corrida</button>

<div class="price" id="preco">R$ 0,00</div>

<p class="note">Tarifa: R$ 2,00 + R$ 1,50 por quilômetro.</p>

<button onclick="solicitar()">Solicitar corrida</button>
</div>
</main>

<script>
let distancia = 0;
let valor = 0;

function gps(){
 if(!navigator.geolocation){
  alert("Seu navegador não suporta GPS.");
  return;
 }
 navigator.geolocation.getCurrentPosition(
  p=>{
   document.getElementById("origem").value =
   p.coords.latitude+","+p.coords.longitude;
   alert("Localização identificada!");
  },
  ()=>alert("Não foi possível obter sua localização. Verifique a permissão do navegador.")
 );
}

async function calcular(){
 const origem=document.getElementById("origem").value.trim();
 const destino=document.getElementById("destino").value.trim();

 if(!origem||!destino){
  alert("Informe a partida e o destino.");
  return;
 }

 try{
  const url="https://router.project-osrm.org/route/v1/driving/";
  const geo=async(endereco)=>{
   if(endereco.includes("," ) && /^-?\d+(\.\d+)?,-?\d+(\.\d+)?$/.test(endereco)){
    const [lat,lon]=endereco.split(",");
    return [Number(lon),Number(lat)];
   }
   const r=await fetch("https://nominatim.openstreetmap.org/search?format=json&limit=1&q="+encodeURIComponent(endereco));
   const d=await r.json();
   if(!d.length) throw Error("Endereço não encontrado: "+endereco);
   return [Number(d[0].lon),Number(d[0].lat)];
  };

  const a=await geo(origem);
  const b=await geo(destino);
  const r=await fetch(url+a.join(",")+";"+b.join(",")+"?overview=false");
  const d=await r.json();
  if(!d.routes||!d.routes.length) throw Error("Rota não encontrada.");

  distancia=d.routes[0].distance/1000;
  valor=2+(distancia*1.5);
  document.getElementById("preco").innerText=
   "R$ "+valor.toFixed(2).replace(".",",");
 }catch(e){
  alert(e.message+" Tente informar os endereços completos.");
 }
}

function solicitar(){
 const origem=document.getElementById("origem").value.trim();
 const destino=document.getElementById("destino").value.trim();
 if(!origem||!destino||valor<=0){
  alert("Primeiro informe os endereços e calcule a corrida.");
  return;
 }
 const mensagem=
 "🚗 NOVA CORRIDA - RODAR\n"+
 "Partida: "+origem+"\n"+
 "Destino: "+destino+"\n"+
 "Distância: "+distancia.toFixed(2)+" km\n"+
 "Valor: R$ "+valor.toFixed(2).replace(".",",");
 alert("Corrida preparada! A integração com o grupo de motoristas será ativada na próxima etapa.");
}
</script>
</body>
</html>
