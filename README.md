<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RicardexTrading - Señales Profesionales</title>
<style>
    body { margin:0; font-family:'Arial',sans-serif; background:#f8f9fa; color:#212529; }
    a { text-decoration:none; color:inherit; }
    header { background:#212529; color:#f8f9fa; padding:20px 40px; display:flex; justify-content:space-between; align-items:center; position:sticky; top:0; z-index:100; }
    header h1 { margin:0; font-size:28px; letter-spacing:1px; }
    nav a { margin-left:20px; color:#f8f9fa; font-weight:bold; transition: color 0.3s; }
    nav a:hover { color:#ffd700; }
    section { padding:60px 20px; max-width:1100px; margin:0 auto; }
    h2 { font-size:32px; margin-bottom:20px; border-bottom:2px solid #ffd700; display:inline-block; padding-bottom:5px; }
    .hero { text-align:center; padding:100px 20px; background:#343a40; color:#f8f9fa; border-radius:10px; }
    .hero h2 { font-size:48px; margin-bottom:20px; }
    .hero p { font-size:20px; margin-bottom:40px; }
    .hero a.button { padding:15px 30px; background:#ffd700; color:#212529; font-weight:bold; border-radius:5px; transition: background 0.3s; }
    .hero a.button:hover { background:#e6c200; }
    .signals { display:grid; grid-template-columns:repeat(auto-fit, minmax(300px,1fr)); gap:20px; }
    .signal-card { background:#fff; padding:20px; border-left:5px solid #ffd700; border-radius:5px; box-shadow:0 4px 12px rgba(0,0,0,0.15); transition: transform 0.3s, box-shadow 0.3s; opacity:0; transform: translateY(20px); position:relative; }
    .signal-card.visible { opacity:1; transform:translateY(0); }
    .signal-card:hover { transform:translateY(-5px); box-shadow:0 6px 18px rgba(0,0,0,0.2); }
    .signal-card h3 { margin-top:0; color:#212529; }
    .signal-card p { margin:5px 0; }
    .card-buttons { margin-top:10px; display:flex; gap:10px; }
    .card-buttons button { padding:5px 10px; font-size:14px; border:none; border-radius:5px; cursor:pointer; }
    .edit-btn { background:#ffc107; color:#212529; }
    .edit-btn:hover { background:#e6b800; }
    .delete-btn { background:#dc3545; color:#fff; }
    .delete-btn:hover { background:#b02a37; }
    .pricing { background:#e9ecef; padding:40px 20px; border-radius:10px; text-align:center; }
    .pricing h3 { margin-bottom:20px; }
    .pricing p { font-size:18px; margin-bottom:20px; }
    .pricing .bank-info { background:#fff; display:inline-block; padding:20px; border-radius:5px; box-shadow:0 2px 6px rgba(0,0,0,0.1); text-align:left; }
    .about { display:flex; flex-wrap:wrap; align-items:center; gap:40px; }
    .about img { max-width:300px; border-radius:10px; }
    .about-text { flex:1; }
    form { display:flex; flex-direction:column; gap:15px; }
    input, textarea { padding:10px; border:1px solid #ced4da; border-radius:5px; font-size:16px
