<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VIP Menu</title>

<style>
body{
    background:#111;
    color:white;
    font-family:Arial,sans-serif;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.menu{
    width:320px;
    background:#1b1b1b;
    border-radius:15px;
    padding:20px;
    box-shadow:0 0 20px rgba(255,0,0,.3);
}

h2{
    text-align:center;
    color:#ff4444;
}

.item{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin:15px 0;
}

.switch{
    width:50px;
    height:25px;
}

.launch{
    width:100%;
    padding:12px;
    border:none;
    border-radius:10px;
    background:#ff4444;
    color:white;
    font-size:16px;
    cursor:pointer;
}
</style>
</head>
<body>

<div class="menu">
    <h2>VIP MENU</h2>

    <div class="item">
        <span>ล็อคหัว</span>
        <input type="checkbox" class="switch">
    </div>

    <div class="item">
        <span>ดูดหัว</span>
        <input type="checkbox" class="switch">
    </div>

    <div class="item">
        <span>กันแดง</span>
        <input type="checkbox" class="switch">
    </div>

    <div class="item">
        <span>กันดำ</span>
        <input type="checkbox" class="switch">
    </div>

    <button class="launch">OPEN GAME</button>
</div>

</body>
</html>
