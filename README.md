<!doctype html>
<html lang="he" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>חנות צעצועים - דמו</title>
  <style>
    :root{--blue:#0b63d6;--muted:#666;}
    *{box-sizing:border-box}
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial; margin:0; padding:20px; background:linear-gradient(#f7fbff,#fff); color:#0b2e50}
    .container{max-width:1100px;margin:0 auto}
    header{ text-align:center; margin-bottom:18px }
    h1{margin:6px 0; color:var(--blue)}
    .grid{display:grid; gap:14px; grid-template-columns:repeat(auto-fit,minmax(220px,1fr))}
    .card{background:#fff;border-radius:12px;box-shadow:0 6px 18px rgba(11,44,97,0.06);overflow:hidden;display:flex;flex-direction:column}
    .card img{width:100%;height:150px;object-fit:cover}
    .card .body{padding:12px;flex:1;display:flex;flex-direction:column;justify-content:space-between}
    .price{color:var(--blue);font-weight:700;margin-top:8px}
    button{cursor:pointer;border:0;padding:10px 12px;border-radius:8px;background:var(--blue);color:#fff;font-weight:600}
    .cart{margin-top:18px;background:#fff;padding:14px;border-radius:12px;box-shadow:0 6px 18px rgba(11,44,97,0.04)}
    .cart h2{margin:0 0 8px 0;color:var(--blue)}
    .cart-list{list-style:none;padding:0;margin:0}
    .cart-list li{display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid #f0f0f0}
    .muted{color:var(--muted)}
    .total{margin-top:10px;font-weight:800;text-align:right}
    .small-btn{background:#e74c3c;padding:6px 8px;border-radius:8px;font-weight:600}
    /* Checkout modal */
    .modal{position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);background:#fff;padding:18px;border-radius:12px;box-shadow:0 20px 50px rgba(0,0,0,0.2);width:90%;max-width:420px;z-index:40}
    .hidden{display:none}
    label{display:block;margin-bottom:6px;font-weight:600}
    input{width:100%;padding:8px;margin-bottom:10px;border-radius:8px;border:1px solid #ddd}
    .row{display:flex;gap:8px}
    .row > *{flex:1}
    .note{font-size:13px;color:#999;margin-top:8px}
    footer{margin-top:24px;text-align:center;color:#999}
    @media (min-width:800px){ .header-row{display:flex;justify-content:space-between;align-items:center} .header-row h1{margin:0} }
  </style>
</head>
<body>
  <div class="container">
    <header class="header-row">
      <div>
        <h1>חנות צעצועים — דמו</h1>
        <div class="muted">הוספת מוצרים לעגלה, הסרה ותשלום דמו</div>
      </div>
      <div></div>
    </header>

    <main>
      <section>
        <div id="products" class="grid"></div>
      </section>

      <section class="cart" id="cartSection">
        <h2>עגלת הקניות שלי</h2>
        <ul id="cartList" class="cart-list"></ul>
        <div class="total" id="totalPrice">סה"כ: ₪0</div>
        <div style="margin-top:10px">
          <button id="checkoutBtn" disabled>עבור לתשלום</button>
        </div>
        <div class="note">זה אתר דמו: **אל תכניס** פרטי כרטיס אמיתי — ההזמנה לא משולמת בפועל.</div>
      </section>
    </main>

    <!-- Checkout modal -->
    <div id="checkoutModal" class="modal hidden" role="dialog" aria-modal="true">
      <h3 style="margin-top:0">טופס תשלום</h3>
      <form id="checkoutForm">
        <label for="name">שם מלא</label>
        <input id="name" name="name" required />

        <label for="email">אימייל</label>
        <input id="email" name="email" type="email" required />

        <label for="address">כתובת למשלוח</label>
        <input id="address" name="address" required />

        <label for="card">מספר כרטיס (דמו)</label>
        <input id="card" name="card" required />

        <div style="display:flex;gap:8px;margin-top:6px">
          <button type="submit" style="flex:1">שלח הזמנה</button>
          <button type="button" id="cancelCheckout" style="flex:1;background:#999">בטל</button>
        </div>
      </form>
    </div>

    <footer>© חנות צעצועים - דמו</footer>
  </div>

  <script>
    // --- נתוני מוצרים (אפשר לשנות פה שמות, מחירים ותמונות) ---
    const products = [
      { id: 1, name: 'קוביות צבעוניות', price: 49, image: 'https://picsum.photos/seed/toy1/400/300' },
      { id: 2, name: 'בובה רכה', price: 79, image: 'https://picsum.photos/seed/toy2/400/300' },
      { id: 3, name: 'משחק הרכבה', price: 99, image: 'https://picsum.photos/seed/toy3/400/300' },
      { id: 4, name: 'מכונית צעצוע', price: 59, image: 'https://picsum.photos/seed/toy4/400/300' }
    ];

    // עגלת הקניות (מחזיקה פריטים עם כמות)
    let cart = [];

    // רינדור המוצרים
    function renderProducts() {
      const container = document.getElementById('products');
      container.innerHTML = products.map(p => `
        <div class="card">
          <img src="${p.image}" alt="${p.name}">
          <div class="body">
            <div>
              <div style="font-weight:700">${p.name}</div>
              <div class="price">₪${p.price}</div>
            </div>
            <div style="margin-top:10px">
              <button class="add-btn" data-id="${p.id}">הוסף לסל</button>
            </div>
          </div>
        </div>
      `).join('');

      // חיבור כפתורים אחרי יצירה
      document.querySelectorAll('.add-btn').forEach(btn => {
        btn.addEventListener('click', () => addToCart(Number(btn.dataset.id)));
      });
    }

    // הוספה לעגלה (מעלה כמות אם כבר קיים)
    function addToCart(productId) {
      const prod = products.find(p => p.id === productId);
      const existing = cart.find(i => i.id === productId);
      if (existing) existing.qty++;
      else cart.push({ id: productId, name: prod.name, price: prod.price, qty: 1 });
      renderCart();
    }

    // הסרת פריט (מקטינה כמות / מסירה)
    function removeFromCart(productId) {
      const idx = cart.findIndex(i => i.id === productId);
      if (idx === -1) return;
      if (cart[idx].qty > 1) cart[idx].qty--;
      else cart.splice(idx,1);
      renderCart();
    }

    // רינדור העגלה
    function renderCart() {
      const list = document.getElementById('cartList');
      list.innerHTML = '';
      if (cart.length === 0) {
        list.innerHTML = '<li class="muted">העגלה ריקה כרגע</li>';
        document.getElementById('checkoutBtn').disabled = true;
        document.getElementById('totalPrice').textContent = 'סה"כ: ₪0';
        return;
      }
      let total = 0;
      cart.forEach(item => {
        total += item.price * item.qty;
        const li = document.createElement('li');
        li.innerHTML = `<span>${item.name} × ${item.qty} — ₪${item.price * item.qty}</span>
                        <button class="small-btn remove-btn" data-id="${item.id}">הסר</button>`;
        list.appendChild(li);
      });
      document.getElementById('totalPrice').textContent = 'סה"כ: ₪' + total;
      document.getElementById('checkoutBtn').disabled = false;

      // חיבור לחצני הסרה
      document.querySelectorAll('.remove-btn').forEach(b => {
        b.addEventListener('click', () => removeFromCart(Number(b.dataset.id)));
      });
    }

    // פתיחה וסגירה של מודל התשלום
    const checkoutModal = document.getElementById('checkoutModal');
    document.getElementById('checkoutBtn').addEventListener('click', () => {
      checkoutModal.classList.remove('hidden');
    });
    document.getElementById('cancelCheckout').addEventListener('click', () => {
      checkoutModal.classList.add('hidden');
    });

    // שליחת הטופס (דמו)
    document.getElementById('checkoutForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const address = document.getElementById('address').value.trim();
      const card = document.getElementById('card').value.trim();

      if (!name || !email || !address || !card) {
        alert('מלא את כל השדות בבקשה');
        return;
      }
[index.html](https://github.com/user-attachments/files/22621272/index.html)

      // חישוב סכום
      const total = cart.reduce((s, it) => s + it.price * it.qty, 0);

      alert('תודה ' + name + '! ההזמנה התקבלה (סה\"כ: ₪' + total + ').\n\nזו מערכת דמו — לא בוצעה תשלום אמיתי.');
      // איפוס
      cart = [];
      renderCart();
      checkoutModal.classList.add('hidden');
      this.reset();
    });

    // אתחול
    renderProducts();
    renderCart();
  </script>
</body>
</html>
  
