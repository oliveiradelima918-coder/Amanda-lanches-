# Amanda-lanches-
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Amanda Lanches | Delivery</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
body{
    background:url("https://images.unsplash.com/photo-1625944333054-4c6bfa2e7c61") center/cover fixed;
}
.overlay{background:rgba(0,0,0,.78);min-height:100vh}
header{text-align:center;padding:25px;color:#FFD700}
header h1{font-size:3rem}
.banner{
    background:url("https://images.unsplash.com/photo-1550547660-d9450f859349") center/cover;
    height:260px;display:flex;align-items:center;justify-content:center
}
.banner h2{background:rgba(0,0,0,.7);padding:15px 30px;color:#FFD700;border-radius:12px}
section{padding:40px 20px;max-width:1200px;margin:auto}
h2{text-align:center;color:#FFD700;margin-bottom:25px}
.menu{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px}
.item{background:#111;color:#fff;border-radius:15px;overflow:hidden}
.item img{width:100%;height:170px;object-fit:cover}
.info{padding:15px}
.price{margin:10px 0;font-size:1.2rem}
button{
    background:#FFD700;border:none;padding:10px;width:100%;
    border-radius:8px;font-weight:bold;cursor:pointer
}
.box{background:#111;color:#fff;padding:25px;border-radius:15px}
input,select{
    width:100%;padding:10px;margin-top:10px;border-radius:8px;border:none
}
.whatsapp{text-align:center;margin-top:30px}
.whatsapp button{
    background:#25D366;color:#fff;font-size:1.1rem;
    border-radius:50px;padding:15px 35px
}
footer{text-align:center;padding:20px;color:#aaa}
</style>
</head>

<body>
<div class="overlay">

<header>
<h1>Amanda Lanches</h1>
<p>Pastéis crocantes • Qualidade premium 😋</p>
</header>

<div class="banner">
<h2>Delivery rápido e confiável</h2>
</div>

<section>
<h2>🍴 Cardápio</h2>
<div class="menu">

<div class="item">
<img src="https://images.unsplash.com/photo-1625944228891-5c0f08e0f6c3">
<div class="info">
<h3>Pastel de Carne</h3>
<p>Massa crocante e recheio especial</p>
<div class="price">R$ 12,90</div>
<button onclick="addCart('Pastel de Carne',12.9)">Adicionar</button>
</div>
</div>

<div class="item">
<img src="https://images.unsplash.com/photo-1604908177522-43244c2dbdb5">
<div class="info">
<h3>Pastel de Queijo</h3>
<p>Queijo derretido premium</p>
<div class="price">R$ 11,90</div>
<button onclick="addCart('Pastel de Queijo',11.9)">Adicionar</button>
</div>
</div>

<div class="item">
<img src="https://images.unsplash.com/photo-1625944333054-4c6bfa2e7c61">
<div class="info">
<h3>Frango c/ Catupiry</h3>
<p>Recheio cremoso e saboroso</p>
<div class="price">R$ 13,90</div>
<button onclick="addCart('Frango c/ Catupiry',13.9)">Adicionar</button>
</div>
</div>

</div>
</section>

<section>
<div class="box">
<h2>🛒 Carrinho</h2>
<ul id="cartList"></ul>
<p id="subtotal"></p>
<p id="deliveryFee"></p>
<h3 id="total"></h3>
</div>
</section>

<section>
<div class="box">
<h2>📍 Endereço</h2>
<input type="text" id="address" placeholder="Digite seu endereço completo">

<h2 style="margin-top:20px;">🚚 Forma de Recebimento</h2>
<select id="deliveryType" onchange="calcTotal()">
<option value="entrega">Entrega</option>
<option value="retirada">Retirar no local</option>
</select>

<h2 style="margin-top:20px;">💳 Pagamento</h2>
<select id="payment">
<option>Pix</option>
<option>Cartão</option>
<option>Dinheiro</option>
</select>
</div>

<div class="whatsapp">
<button onclick="sendWhats()">📲 Finalizar pedido no WhatsApp</button>
</div>
</section>

<footer>
© 2026 Amanda Lanches • Todos os direitos reservados
</footer>

</div>

<script>
let cart=[];
let subtotal=0;
const deliveryTax=5;

function addCart(name,price){
    cart.push({name,price});
    subtotal+=price;
    renderCart();
}

function renderCart(){
    let list=document.getElementById("cartList");
    list.innerHTML="";
    cart.forEach(i=>{
        let li=document.createElement("li");
        li.textContent=`✔️ ${i.name} - R$ ${i.price.toFixed(2)}`;
        list.appendChild(li);
    });
    calcTotal();
}

function calcTotal(){
    let type=document.getElementById("deliveryType").value;
    let tax= type==="entrega" ? deliveryTax : 0;
    document.getElementById("subtotal").innerText=`Subtotal: R$ ${subtotal.toFixed(2)}`;
    document.getElementById("deliveryFee").innerText=`Taxa de entrega: R$ ${tax.toFixed(2)}`;
    document.getElementById("total").innerText=`Total: R$ ${(subtotal+tax).toFixed(2)}`;
}

function sendWhats(){
    let address=document.getElementById("address").value;
    let type=document.getElementById("deliveryType").value;
    let payment=document.getElementById("payment").value;
    let tax= type==="entrega" ? deliveryTax : 0;
    let total=subtotal+tax;

    let msg="🍴 *Pedido Amanda Lanches*%0A%0A";
    cart.forEach(i=>msg+=`• ${i.name} - R$ ${i.price.toFixed(2)}%0A`);
    msg+=`%0ASubtotal: R$ ${subtotal.toFixed(2)}`;
    msg+=`%0ATaxa: R$ ${tax.toFixed(2)}`;
    msg+=`%0A*Total: R$ ${total.toFixed(2)}*`;
    msg+=`%0A%0A🚚 ${type}`;
    msg+=`%0A📍 Endereço: ${address}`;
    msg+=`%0A💳 Pagamento: ${payment}`;

    window.open("https://wa.me/5599999999999?text="+msg,"_blank");
}
</script>

</body>
</html>
