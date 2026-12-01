
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NETAM FILMS AUTO TRACKER</title>
<style>
*{box-sizing:border-box}
body{margin:0;min-height:100vh;padding:20px;display:flex;align-items:center;justify-content:center;background:#080808;color:white;font-family:Arial,sans-serif}
.container{width:100%;max-width:420px;padding:28px;background:#151515;border:1px solid #c49a43;border-radius:18px;box-shadow:0 0 25px #c49a3530}
.logo{text-align:center;color:#e5b84b;font-size:25px;font-weight:bold}
.sub{text-align:center;color:#aaa;font-size:12px;margin:8px 0 28px}
h2{text-align:center}
.tabs{display:flex;gap:10px;margin:22px 0}
.tabs button{flex:1;padding:13px;border:1px solid #c49a43;border-radius:8px;background:#222;color:white}
.tabs button.active{background:#d2a441;color:#111;font-weight:bold}
label{display:block;margin:16px 0 8px}
input{width:100%;padding:14px;background:#090909;border:1px solid #444;border-radius:8px;color:white;font-size:16px}
.login{width:100%;margin-top:24px;padding:15px;background:#d2a441;color:#111;border:0;border-radius:8px;font-weight:bold;font-size:16px}
.note{text-align:center;color:#999;font-size:12px;margin-top:20px}
</style>
</head>
<body>
<div class="container">
<div class="logo">NETAM FILMS</div>
<div class="sub">PRODUCTION • AUTO TRACKER</div>
<h2>Welcome Back</h2>
<div class="tabs">
<button id="driver" class="active" type="button" onclick="choose('driver')">Driver Login</button>
<button id="admin" type="button" onclick="choose('admin')">Admin Login</button>
</div>
<form onsubmit="login(event)">
<label>Mobile Number / Login ID</label>
<input id="mobile" type="text" placeholder="Enter login ID" required>
<label>Password</label>
<input id="password" type="password" placeholder="Enter password" required>
<button class="login" type="submit">LOGIN</button>
</form>
<div class="note" id="message">Secure Driver Login</div>
</div>
<script>
let role="driver";
function choose(value){
role=value;
document.getElementById("driver").classList.toggle("active",value==="driver");
document.getElementById("admin").classList.toggle("active",value==="admin");
document.getElementById("message").innerText=value==="driver"?"Secure Driver Login":"Administrator Login";
}
function login(event){
event.preventDefault();
alert("Login system abhi Supabase se connect nahi hua hai.");
}
</script>
</body>
</html>
