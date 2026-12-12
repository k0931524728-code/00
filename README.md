<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>神奇寶貝倒數時鐘</title>

<style>
body{
    margin:0;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#ffcb05,#3b4cca);
    font-family:'Arial',sans-serif;
}

.container{
    text-align:center;
    background:white;
    padding:40px;
    border-radius:20px;
    box-shadow:0 8px 25px rgba(0,0,0,0.25);
    max-width:600px;
}

h1{
    color:#3b4cca;
}

#countdown{
    font-size:2rem;
    font-weight:bold;
    margin:20px 0;
    color:#ff0000;
}

img{
    width:220px;
    animation:bounce 1.5s infinite;
}

@keyframes bounce{
    0%,100%{transform:translateY(0);}
    50%{transform:translateY(-15px);}
}
</style>
</head>

<body>
<div class="container">

    <h1>⚡ 神奇寶貝倒數時鐘 ⚡</h1>

    <img src="https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/25.png"
         alt="皮卡丘">

    <div id="countdown"></div>

</div>

<script>

// 設定目標時間
const targetDate = new Date("2027-03-12 00:00:00");

function updateCountdown(){

    const now = new Date();
    const diff = targetDate - now;

    if(diff <= 0){
        document.getElementById("countdown").innerHTML =
            "🎉 倒數結束！";
        return;
    }

    const days = Math.floor(diff / (1000*60*60*24));
    const hours = Math.floor((diff % (1000*60*60*24)) / (1000*60*60));
    const minutes = Math.floor((diff % (1000*60*60)) / (1000*60));
    const seconds = Math.floor((diff % (1000*60)) / 1000);

    document.getElementById("countdown").innerHTML =
        `${days} 天 ${hours} 小時 ${minutes} 分 ${seconds} 秒`;
}

setInterval(updateCountdown,1000);
updateCountdown();

</script>
</body>
</html>
