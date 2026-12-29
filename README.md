<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>وَجد — WAJD | متجرك الإلكتروني الشامل</title>
  <style>
    :root {
      --bg: #f6f2ea;
      --surface: #fffdf9;
      --surface-2: #efe9dd;
      --text: #221d17;
      --muted: #6c6257;
      --gold: #b89246;
      --gold-dark: #8e6c2b;
      --border: #dfd5c3;
      --ok: #1f6f4a;
      --warn: #9a5b13;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }
    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(255, 253, 249, 0.95);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
    }
    .wrap { max-width: 1160px; margin: 0 auto; padding: 0 16px; }
    .nav {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 0;
    }
    .brand { display: flex; flex-direction: column; }
    .brand strong { font-size: 1.45rem; color: var(--gold-dark); letter-spacing: 0.5px; }
    .brand span { font-size: 0.78rem; color: var(--muted); }
    .nav-actions { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
    button, input, select, textarea {
      font: inherit;
      border-radius: 10px;
      border: 1px solid var(--border);
      padding: 8px 12px;
      background: var(--surface);
      color: var(--text);
    }
    button { cursor: pointer; transition: 0.15s ease; }
    .btn-gold {
      background: linear-gradient(135deg, var(--gold), var(--gold-dark));
      color: #fff;
      border: none;
      font-weight: 600;
    }
    .btn-soft { background: var(--surface-2); }
    .cats-bar {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding: 10px 0;
      border-top: 1px solid var(--border);
    }
    .cat-pill {
      white-space: nowrap;
      padding: 6px 14px;
      border-radius: 999px;
      background: var(--surface);
      border: 1px solid var(--border);
      font-size: 0.92rem;
    }
    .cat-pill.active {
      background: var(--gold-dark);
      color: #fff;
      border-color: var(--gold-dark);
    }
    .hero {
      margin: 20px 0;
      padding: 32px 24px;
      border-radius: 18px;
      background: linear-gradient(135deg, #fffdf9 0%, #efe6d4 100%);
      border: 1px solid var(--border);
      display: grid;
      gap: 12px;
    }
    .hero h1 { margin: 0; font-size: clamp(1.5rem, 3vw, 2.2rem); }
    .trust-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 12px;
      margin: 16px 0 28px;
    }
    .trust-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      text-align: center;
      font-weight: 600;
    }
    h2 { margin: 26px 0 12px; font-size: 1.35rem; }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(235px, 1fr));
      gap: 16px;
    }
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
    .badge {
      align-self: flex-start;
      background: #f6e7c6;
      color: var(--gold-dark);
      font-size: 0.78rem;
      font-weight: 700;
      padding: 2px 9px;
      border-radius: 999px;
    }
    .price { font-weight: 700; font-size: 1.05rem; color: var(--gold-dark); }
    .muted { color: var(--muted); font-size: 0.9rem; }
    .panel {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 20px;
      margin: 24px 0;
    }
    table { width: 100%; border-collapse: collapse; font-size: 0.92rem; }
    th, td { border-bottom: 1px solid var(--border); padding: 8px; text-align: right; }
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(34, 29, 23, 0.55);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 50;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: 100%;
      max-width: 460px;
      background: var(--surface);
      border-radius: 16px;
      padding: 20px;
      border: 1px solid var(--border);
      display: grid;
      gap: 10px;
    }
    footer {
      margin-top: 40px;
      padding: 24px 0;
      border-top: 1px solid var(--border);
      text-align: center;
      color: var(--muted);
      font-size: 0.9rem;
    }
    .hidden { display: none; }
  </style>
</head>
<body>
  <header>
    <div class="wrap">
      <div class="nav">
        <div class="brand">
          <strong>وَجد — WAJD</strong>
          <span>متجرك الإلكتروني الشامل</span>
        </div>
        <input id="searchInput" type="search" placeholder="ابحث عن منتج..." style="min-width: 210px;" />
        <div class="nav-actions">
          <button class="btn-soft" id="btnAuth">تسجيل / حساب</button>
          <button class="btn-soft" id="btnCart">السلة (<span id="cartCount">0</span>)</button>
          <button class="btn-gold" id="btnAdminToggle">لوحة التحكم</button>
        </div>
      </div>
      <div class="cats-bar" id="catsBar"></div>
    </div>
  </header>

  <main class="wrap">
    <section id="storeView">
      <div class="hero">
        <span class="badge">تشكيلة وَجد المختارة</span>
        <h1>اكتشف أحدث المنتجات بعناية وجودة تدوم</h1>
        <p class="muted">تصفح بحرية جميع الأقسام، وعند الإضافة للسلة أو إتمام الطلب يُنشأ ملفك ويصدر رقم طلب فريد.</p>
        <div>
          <button class="btn-gold" onclick="document.getElementById('varietySection').scrollIntoView({behavior:'smooth'})">تسوق العروض الآن</button>
        </div>
      </div>

      <div class="trust-grid">
        <div class="trust-card">توصيل سريع</div>
        <div class="trust-card">دفع آمن</div>
        <div class="trust-card">إرجاع سهل</div>
        <div class="trust-card">دعم 24/7</div>
      </div>

      <div id="varietySection">
        <h2>متنوعات (عروض وتخفيضات)</h2>
        <div class="grid" id="varietyGrid"></div>
      </div>

      <h2>المنتجات</h2>
      <div class="grid" id="productsGrid"></div>
    </section>

    <section id="adminView" class="panel hidden">
      <div style="display:flex; flex-wrap:wrap; justify-content:space-between; gap:10px; align-items:center;">
        <h2 style="margin:0;">لوحة تحكم وَجد</h2>
        <div style="display:flex; gap:8px; flex-wrap:wrap;">
          <button class="btn-soft" id="btnExportCsv">تصدير العملاء CSV</button>
          <button class="btn-gold" id="btnAiSummary">مساعد وَجد الذكي (تقرير معاينة)</button>
          <button class="btn-soft" id="btnBackStore">العودة للمتجر</button>
        </div>
      </div>
      <div id="aiReportBox" class="panel hidden" style="background:var(--surface-2);"></div>

      <h3>إضافة منتج جديد</h3>
      <form id="addProductForm" style="display:grid; grid-template-columns:repeat(auto-fit,minmax(170px,1fr)); gap:10px;">
        <input name="title" placeholder="اسم المنتج" required />
        <select name="category">
          <option value="الأطفال">الأطفال</option>
          <option value="المنزل">المنزل</option>
          <option value="الإلكترونيات">الإلكترونيات</option>
          <option value="أزياء نسائية">أزياء نسائية</option>
          <option value="ملابس رجالية">ملابس رجالية</option>
        </select>
        <input name="price" type="number" step="0.01" placeholder="السعر (ر.س)" required />
        <input name="discount" type="number" min="0" max="90" placeholder="خصم متنوعات %" value="0" />
        <button class="btn-gold" type="submit">إضافة</button>
      </form>

      <h3>الطلبات</h3>
      <div style="overflow-x:auto;">
        <table>
          <thead>
            <tr>
              <th>رقم الطلب</th>
              <th>العميل</th>
              <th>الإجمالي</th>
              <th>الحالة</th>
              <th>إجراء</th>
            </tr>
          </thead>
          <tbody id="ordersBody"></tbody>
        </table>
      </div>

      <h3>العملاء</h3>
      <div style="overflow-x:auto;">
        <table>
          <thead>
            <tr>
              <th>الاسم</th>
              <th>الجوال</th>
              <th>البريد</th>
            </tr>
          </thead>
          <tbody id="customersBody"></tbody>
        </table>
      </div>
    </section>
  </main>

  <footer>
    وَجد — WAJD | جميع الحقوق محفوظة — نسخة GitHub Pages (تخزين محلي مبدئي قابل للربط لاحقًا)
  </footer>

  <!-- نافذة التسجيل -->
  <div class="modal-backdrop" id="authModal">
    <div class="modal">
      <h3 style="margin:0;">تسجيل حساب عميل في وَجد</h3>
      <form id="authForm" style="display:grid; gap:10px;">
        <input name="name" placeholder="الاسم الكامل" required />
        <input name="phone" placeholder="رقم الجوال" required />
        <input name="email" type="email" placeholder="البريد الإلكتروني" required />
        <button class="btn-gold" type="submit">حفظ والمتابعة</button>
        <button type="button" class="btn-soft" onclick="closeModal('authModal')">إغلاق</button>
      </form>
    </div>
  </div>

  <!-- نافذة السلة -->
  <div class="modal-backdrop" id="cartModal">
    <div class="modal">
      <h3 style="margin:0;">سلة التسوق</h3>
      <div id="cartItems"></div>
      <div id="cartTotal" style="font-weight:700;"></div>
      <button class="btn-gold" id="btnCheckout">إتمام الطلب وإصدار رقم طلب</button>
      <button type="button" class="btn-soft" onclick="closeModal('cartModal')">إغلاق</button>
    </div>
  </div>

  <script>
    const CATEGORIES = ["الكل", "الأطفال", "المنزل", "الإلكترونيات", "أزياء نسائية", "ملابس رجالية"];
    const STORAGE_KEY = "wajd_store_v1";

    const defaultState = {
      activeCategory: "الكل",
      search: "",
      currentUser: null,
      customers: [],
      cart: [],
      orders: [],
      products: [
        { id: 1, title: "طقم أطفال قطني ناعم", category: "الأطفال", price: 129, discount: 20 },
        { id: 2, title: "مبخرة ومنظم منزل عصري", category: "المنزل", price: 185, discount: 15 },
        { id: 3, title: "سماعة لاسلكية بعزل ضوضاء", category: "الإلكترونيات", price: 340, discount: 0 },
        { id: 4, title: "عباية ساتان هادئة", category: "أزياء نسائية", price: 420, discount: 25 },
        { id: 5, title: "قميص رجالي كتان فاخر", category: "ملابس رجالية", price: 195, discount: 0 }
      ]
    };

    let state = loadState();
    let pendingProductId = null;

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        return raw ? { ...defaultState, ...JSON.parse(raw) } : structuredClone(defaultState);
      } catch {
        return structuredClone(defaultState);
      }
    }
    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }
    function openModal(id) { document.getElementById(id).classList.add("open"); }
    function closeModal(id) { document.getElementById(id).classList.remove("open"); }

    function finalPrice(p) {
      return p.discount > 0 ? +(p.price * (1 - p.discount / 100)).toFixed(2) : p.price;
    }

    function renderCats() {
      const bar = document.getElementById("catsBar");
      bar.innerHTML = "";
      CATEGORIES.forEach(cat => {
        const b = document.createElement("button");
        b.className = "cat-pill" + (state.activeCategory === cat ? " active" : "");
        b.textContent = cat;
        b.onclick = () => { state.activeCategory = cat; saveState(); renderAll(); };
        bar.appendChild(b);
      });
    }

    function productCardHtml(p) {
      const fp = finalPrice(p);
      return `
        <div class="card">
          ${p.discount > 0 ? <span class="badge">خصم ${p.discount}%</span> : <span class="badge">${p.category}</span>}
          <strong>${p.title}</strong>
          <span class="muted">${p.category}</span>
          <div class="price">${fp} ر.س ${p.discount > 0 ? <span class="muted" style="text-decoration:line-through;font-weight:400;">${p.price}</span> : ""}</div>
          <button class="btn-gold" onclick="addToCart(${p.id})">أضف إلى السلة</button>
        </div>
      `;
    }

    function renderProducts() {
      const q = state.search.trim().toLowerCase();
      const filtered = state.products.filter(p => {
        const catOk = state.activeCategory === "الكل" || p.category === state.activeCategory;
        const qOk = !q || p.title.toLowerCase().includes(q) || p.category.toLowerCase().includes(q);
        return catOk && qOk;
      });
      const variety = filtered.filter(p => p.discount > 0);
      document.getElementById("varietyGrid").innerHTML =
        variety.length ? variety.map(productCardHtml).join("") : <p class="muted">لا توجد عروض مطابقة حاليًا.</p>;
      document.getElementById("productsGrid").innerHTML =
        filtered.length ? filtered.map(productCardHtml).join("") : <p class="muted">لا توجد منتجات مطابقة.</p>;
    }

    function addToCart(productId) {
      if (!state.currentUser) {
        pendingProductId = productId;
        openModal("authModal");
        return;
      }
      const item = state.cart.find(c => c.productId === productId);
      if (item) item.qty += 1;
      else state.cart.push({ productId, qty: 1 });
      saveState();
      updateCartBadge();
      openModal("cartModal");
      renderCart();
    }

    function updateCartBadge() {
      const totalQty = state.cart.reduce((s, c) => s + c.qty, 0);
      document.getElementById("cartCount").textContent = totalQty;
    }

    function renderCart() {
      const box = document.getElementById("cartItems");
      if (!state.cart.length) {
        box.innerHTML = <p class="muted">السلة فارغة.</p>;
        document.getElementById("cartTotal").textContent = "";
        return;
      }
      let total = 0;
      box.innerHTML = state.cart.map(c => {
        const p = state.products.find(x => x.id === c.productId);
        if (!p) return "";
        const sub = finalPrice(p) * c.qty;
        total += sub;
        return `<div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px solid var(--border);">
          <span>${p.title} × ${c.qty}</span>
          <strong>${sub.toFixed(2)} ر.س</strong>
        </div>`;
      }).join("");
      document.getElementById("cartTotal").textContent = الإجمالي: ${total.toFixed(2)} ر.س;
    }

    function renderAdmin() {
      document.getElementById("ordersBody").innerHTML = state.orders.map(o => `
        <tr>
          <td>${o.orderNumber}</td>
          <td>${o.customerName}</td>
          <td>${o.total.toFixed(2)} ر.س</td>
          <td>${o.status === "confirmed" ? "مؤكد" : "بانتظار التأكيد"}</td>
          <td>${o.status !== "confirmed" ? <button class="btn-soft" onclick="confirmOrder('${o.orderNumber}')">تأكيد الدفع</button> : "—"}</td>
        </tr>
      ).join("") || `<tr><td colspan="5" class="muted">لا توجد طلبات بعد.</td></tr>;

      document.getElementById("customersBody").innerHTML = state.customers.map(c => `
        <tr><td>${c.name}</td><td>${c.phone}</td><td>${c.email}</td></tr>
      ).join("") || `<tr><td colspan="3" class="muted">لا يوجد عملاء مسجلون بعد.</td></tr>;
    }

    function confirmOrder(orderNumber) {
      const order = state.orders.find(o => o.orderNumber === orderNumber);
      if (!order) return;
      order.status = "confirmed";
      saveState();
      renderAdmin();
    }

    document.getElementById("authForm").onsubmit = (e) => {
      e.preventDefault();
      const fd = new FormData(e.target);
      const user = {
        name: fd.get("name").toString().trim(),
        phone: fd.get("phone").toString().trim(),
        email: fd.get("email").toString().trim()
      };
      state.currentUser = user;
      if (!state.customers.some(c => c.email === user.email)) {
        state.customers.push(user);
      }
      saveState();
      closeModal("authModal");
      if (pendingProductId) {
        const id = pendingProductId;
        pendingProductId = null;
        addToCart(id);
      }
    };

    document.getElementById("btnCheckout").onclick = () => {
      if (!state.currentUser || !state.cart.length) return;
      const total = state.cart.reduce((s, c) => {
        const p = state.products.find(x => x.id === c.productId);
        return s + (p ? finalPrice(p) * c.qty : 0);
      }, 0);
      const orderNumber = "WJD-" + Math.floor(1000 + Math.random() * 9000);
      state.orders.unshift({
        orderNumber,
        customerName: state.currentUser.name,
        total,
        status: "pending_confirmation",
        createdAt: new Date().toISOString()
      });
      state.cart = [];
      saveState();
      updateCartBadge();
      renderCart();
      closeModal("cartModal");
      alert(تم إنشاء طلبك بنجاح! رقم الطلب: ${orderNumber});
    };

    document.getElementById("addProductForm").onsubmit = (e) => {
      e.preventDefault();
      const fd = new FormData(e.target);
      state.products.unshift({
        id: Date.now(),
        title: fd.get("title").toString().trim(),
        category: fd.get("category").toString(),
        price: Number(fd.get("price")),
        discount: Number(fd.get("discount") || 0)
      });
      saveState();
      e.target.reset();
      renderProducts();
    };

    document.getElementById("btnExportCsv").onclick = () => {
      const headers = ["الاسم", "الجوال", "البريد الإلكتروني"];
      const rows = state.customers.map(c => [c.name, c.phone, c.email]);
      const csv = "\uFEFF" + [headers, ...rows].map(r => r.map(v => "${String(v).replace(/"/g, '""')}").join(",")).join("\n");
      const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "wajd-customers.csv";
      a.click();
      URL.revokeObjectURL(url);
    };

    document.getElementById("btnAiSummary").onclick = () => {
      const confirmed = state.orders.filter(o => o.status === "confirmed");
      const revenue = confirmed.reduce((s, o) => s + o.total, 0);
      const box = document.getElementById("aiReportBox");
      box.classList.remove("hidden");
      box.innerHTML = `
        <strong>ملخص معاينة (محلي):</strong>
        <p class="muted">عدد العملاء: ${state.customers.length} | إجمالي الطلبات: ${state.orders.length} | المبيعات المؤكدة: ${revenue.toFixed(2)} ر.س</p>
        <p class="muted">توصية: ركّز ترويج «متنوعات» على المنتجات ذات الخصم الأعلى لرفع معدل التحويل.</p>
      `;
    };

    document.getElementById("btnAuth").onclick = () => openModal("authModal");
    document.getElementById("btnCart").onclick = () => { renderCart(); openModal("cartModal"); };
    document.getElementById("btnAdminToggle").onclick = () => {
      document.getElementById("storeView").classList.add("hidden");
      document.getElementById("adminView").classList.remove("hidden");
      renderAdmin();
    };
    document.getElementById("btnBackStore").onclick = () => {
      document.getElementById("adminView").classList.add("hidden");
      document.getElementById("storeView").classList.remove("hidden");
    };
    document.getElementById("searchInput").oninput = (e) => {
      state.search = e.target.value;
      renderProducts();
    };

    function renderAll() {
      renderCats();
      renderProducts();
      updateCartBadge();
    }
    renderAll();
  </script>
</body>
</html>
