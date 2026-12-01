# netam-films-auto-tracker-v2

<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NETAM FILMS AUTO TRACKER</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#080808;
 color:white;
 min-height:100vh;
 display:flex;
 justify-content:center;
 align-items:center;
 padding:20px;
}
.container{
 width:100%;
 max-width:420px;
 background:#151515;
 border:1px solid #b58b35;
 border-radius:18px;
 padding:25px;
 box-shadow:0 0 25px #b58b3525;
}
.logo{
 text-align:center;
 color:#e5b84b;
 font-size:25px;
 font-weight:bold;
 letter-spacing:1px;
}
.sub{
 text-align:center;
 color:#aaa;
 font-size:12px;
 margin:8px 0 25px;
}
h2{text-align:center;font-size:21px}
.tabs{display:flex;gap:10px;margin:20px 0}
.tabs button{
 flex:1;padding:12px;border-radius:8px;
 border:1px solid #b58b35;
 background:#222;color:white;
}
.tabs button.active{background:#c79b3b;color:#111}
label{display:block;margin:15px 0 7px;color:#ddd}
input{
 width:100%;padding:14px;border-radius:8px;
 border:1px solid #444;background:#090909;
 color:white;font-size:16px;
}
.login{
 width:100%;padding:14px;margin-top:22px;
 border:0;border-radius:8px;
 background:#d2a441;color:#111;
 font-size:16px;font-weight:bold;
}
.note{text-align:center;color:#888;font-size:12px;margin-top:20px}
</style>
</head>
<body>
<div class="container">
 <div class="logo">NETAM FILMS</div>
 <div class="sub">PRODUCTION • AUTO TRACKER</div>

 <h2>Welcome Back</h2>

 <div class="tabs">
  <button id="driver" class="active" onclick="choose('driver')">Driver Login</button>
  <button id="admin" onclick="choose('admin')">Admin Login</button>
 </div>

 <form onsubmit="login(event)">
  <label>Mobile Number / Login ID</label>
  <input id="mobile" type="text" placeholder="Enter login ID" required>

  <label>Password</label>
  <input id="password" type="password" placeholder="Enter password" required>

  <button class="login" type="submit">LOGIN</button>
 </form>

 <div class="note" id="message">
  Secure Driver Login
 </div>
</div>

<script>
let role="driver";

function choose(value){
 role=value;
 document.getElementById("driver").classList.toggle("active",value==="driver");
 document.getElementById("admin").classList.toggle("active",value==="admin");
 document.getElementById("message").innerText=
 value==="driver"?"Secure Driver Login":"Administrator Login";
}

function login(event){
 event.preventDefault();
 alert("Login system abhi Supabase se connect nahi hua hai. Agla step connection hai.");
}
</script>
</body>
</html>
