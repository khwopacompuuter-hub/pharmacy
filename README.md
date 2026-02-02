# pharmacy

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mega Pharmacy Management System</title>
    <style>
        :root {
            --primary: #0f4c81;
            --secondary: #16a34a;
            --accent: #f59e0b;
            --danger: #dc2626;
            --bg: #f1f5f9;
            --card: #ffffff;
            --warning: #fef08a; /* Color for Low Stock */
        }
        body { margin: 0; font-family: 'Segoe UI', Arial; background: var(--bg); }
        .page { display: none; padding: 20px; max-width: 1200px; margin: auto; }
        .page.active { display: block; }
        
        nav { 
            background: linear-gradient(90deg, var(--primary), #0c3a63); 
            color: white; padding: 14px 22px; 
            display: none; justify-content: space-between; align-items: center;
        }
        nav button { background: none; border: none; color: white; margin-left: 15px; cursor: pointer; font-weight: 500; }
        nav button:hover { text-decoration: underline; }

        .card { background: var(--card); padding: 25px; border-radius: 10px; margin-bottom: 20px; box-shadow: 0 10px 20px rgba(0,0,0,.05); }
        h1, h2, h3 { color: var(--primary); }
        input, select { padding: 8px; margin: 6px; border-radius: 6px; border: 1px solid #cbd5e1; }
        
        button.action { background: var(--secondary); color: white; border: none; border-radius: 6px; padding: 10px 18px; cursor: pointer; transition: 0.2s; font-weight: bold; }
        button.action:hover { background: #15803d; }
        button.edit-btn { background: var(--accent); color: white; border: none; padding: 5px 10px; border-radius: 4px; cursor: pointer; margin-right: 5px; }
        button.delete-btn { background: var(--danger); color: white; border: none; padding: 5px 10px; border-radius: 4px; cursor: pointer; }
        
        table { width: 100%; border-collapse: collapse; margin-top: 10px; }
        th, td { border: 1px solid #e5e7eb; padding: 12px; text-align: center; }
        th { background: #e0f2fe; }
        
        img.thumb { width: 45px; height: 45px; object-fit: cover; border-radius: 6px; background: #eee; }
        
        /* Status Classes */
        .expired { background: #fee2e2 !important; }
        .expiring { background: #fff7e6; }
        .low-stock { background: var(--warning); border: 2px solid #eab308; }
        
        #printableInvoice { border: 2px solid #ddd; padding: 20px; margin-top: 20px; background: #fff; }
        .bill-header { text-align: center; border-bottom: 2px solid #333; padding-bottom: 10px; margin-bottom: 20px; }
        .setting-row { margin-bottom: 15px; }
        .setting-row label { display: block; font-weight: bold; margin-bottom: 5px; color: #475569; }
        
        .search-box { width: 100%; padding: 12px; font-size: 16px; border: 2px solid var(--primary); margin-bottom: 15px; box-sizing: border-box; }
        .badge { padding: 4px 8px; border-radius: 4px; font-size: 11px; font-weight: bold; text-transform: uppercase; }
        .badge-low { background: #ca8a04; color: white; }
    </style>
</head>
<body>

<div id="loginScreen" style="height:100vh; display:flex; align-items:center; justify-content:center; background:linear-gradient(135deg,#0f4c81,#16a34a)">
    <div class="card" style="max-width:400px; text-align:center; width: 90%;">
        <h1>🏥 Mega Pharmacy</h1>
        <p>Pharmacy Management System</p>
        <input id="userInp" placeholder="Username" style="width:80%"><br>
        <input id="passInp" type="password" placeholder="Password" style="width:80%"><br>
        <select id="roleInp" style="width:85%">
            <option value="admin">Admin</option>
            <option value="staff">Staff</option>
        </select><br><br>
        <button class="action" style="width:85%;" onclick="handleLogin()">Login</button>
    </div>
</div>

<nav id="navbar">
    <b id="navBrand">🏥 Mega Pharmacy</b>
    <div>
        <button id="navInv" onclick="showPage('inventory')">Inventory</button>
        <button onclick="showPage('billing')">Billing</button>
        <button id="navRev" onclick="showPage('revenue')">Revenue</button>
        <button id="navGraph" onclick="showPage('graph')">Profit Graph</button>
        <button onclick="showPage('about')">About Us</button>
        <button id="navSet" onclick="showPage('settings')">Settings</button>
        <button onclick="logout()" style="color: #fca5a5;">Logout</button>
    </div>
</nav>

<div id="inventory" class="page">
    <h2>Inventory Management</h2>
    <div class="card">
        <input id="medName" placeholder="Medicine Name">
        <input id="medPhoto" placeholder="Image URL">
        <input id="medCost" type="number" placeholder="Cost Price">
        <input id="medPrice" type="number" placeholder="Sale Price">
        <input id="medQty" type="number" placeholder="Quantity">
        <input id="medExp" type="date">
        <button class="action" id="medSubmitBtn" onclick="addMed()">Add Medicine</button>
        <button class="action" id="cancelEditBtn" style="background:gray; display:none;" onclick="cancelEdit()">Cancel</button>
    </div>
    
    <div class="card">
        <input type="text" id="invSearch" class="search-box" placeholder="🔍 Search medicine by name..." onkeyup="refreshUI()">
        <table>
            <thead>
                <tr><th>Photo</th><th>Name</th><th>Cost</th><th>Price</th><th>Qty</th><th>Status</th><th>Expiry</th><th>Actions</th></tr>
            </thead>
            <tbody id="invTableBody"></tbody>
        </table>
    </div>
</div>

<div id="billing" class="page">
    <h2>New Invoice</h2>
    <div class="card">
        <div style="display: flex; gap: 10px; flex-wrap: wrap; margin-bottom: 10px;">
            <input id="custName" placeholder="Customer Name" style="flex: 1;">
            <input id="custPhone" placeholder="Phone Number" style="flex: 1;">
        </div>
        <div style="display: flex; gap: 10px; align-items: center; flex-wrap: wrap; background: #f8fafc; padding: 10px; border-radius: 8px;">
            <label>Select Medicine:</label>
            <select id="billMedSelect" style="flex: 2;"></select>
            <input id="billQty" type="number" placeholder="Qty" value="1" min="1" style="width: 80px;">
            <button class="action" onclick="addToBill()">Add to List</button>
        </div>
    </div>

    <div class="card" id="printableInvoice">
        <div id="billHeader" class="bill-header" style="display: block;">
            <h1 id="invPharmacyName">Mega Pharmacy</h1>
            <p id="invPharmacySlogan">Your Health, Our Priority</p>
            <div style="display: flex; justify-content: space-between; text-align: left; margin-top: 20px;">
                <div>
                    <p><b>Customer:</b> <span id="dispCustName">---</span></p>
                    <p><b>Phone:</b> <span id="dispCustPhone">---</span></p>
                </div>
                <div>
                    <p><b>Date:</b> <span id="invDate">---</span></p>
                    <p><b>Invoice #:</b> <span id="invNum">---</span></p>
                </div>
            </div>
        </div>

        <h3>Medicine List</h3>
        <table>
            <thead>
                <tr><th>Description</th><th>Unit Price</th><th>Qty</th><th>Total</th></tr>
            </thead>
            <tbody id="billItemsBody"></tbody>
        </table>

        <div style="text-align: right; margin-top: 20px;">
            <h2 style="color: #333;">Total Amount: Rs <span id="billDisplayTotal">0</span></h2>
            <button class="action" onclick="finalizeBill()">Finalize & Save Bill</button>
            <button class="action" style="background: #64748b;" onclick="resetBill()">Clear / New Bill</button>
        </div>
    </div>
</div>

<div id="revenue" class="page">
    <h2>Financial Overview</h2>
    <div class="stats" style="display: flex; gap: 15px; margin-bottom: 20px;">
        <div class="card" style="flex: 1; text-align: center;"><h3>Total Sales</h3><p id="revSales" style="font-size: 24px; font-weight: bold;">0</p></div>
        <div class="card" style="flex: 1; text-align: center;"><h3>Total Cost</h3><p id="revCosts" style="font-size: 24px; font-weight: bold;">0</p></div>
        <div class="card" style="flex: 1; text-align: center;"><h3>Net Profit</h3><p id="revProfit" style="font-size: 24px; font-weight: bold; color: var(--secondary);">0</p></div>
    </div>
    
    <div class="card">
        <h3>Sales Ledger (Detailed Profit per Sale)</h3>
        <table>
            <thead>
                <tr>
                    <th>Date</th>
                    <th>Customer</th>
                    <th>Medicine Sold</th>
                    <th>Total Sale (Rs)</th>
                    <th>Net Profit (Rs)</th>
                    <th>Actions</th>
                </tr>
            </thead>
            <tbody id="salesLedgerBody"></tbody>
        </table>
    </div>
</div>

<div id="graph" class="page">
    <h2>Profit Trends</h2>
    <div class="card">
        <canvas id="profitCanvas" width="1000" height="400"></canvas>
    </div>
</div>

<div id="about" class="page">
    <div class="card">
        <h1>About Mega Pharmacy System</h1>
        <p>An advanced ERP solution for modern pharmaceutical management.</p>
        <div style="display: flex; gap: 20px;">
            <div class="card" style="flex: 1; background: #f8fafc;"><h4>Version</h4><p>2.1.0</p></div>
            <div class="card" style="flex: 1; background: #f8fafc;"><h4>System</h4><p>Stable</p></div>
        </div>
    </div>
</div>

<div id="settings" class="page">
    <h2>Clinic & System Settings</h2>
    <div class="card" style="max-width: 600px;">
        <div class="setting-row">
            <label>Pharmacy Name</label>
            <input id="setClinicName" placeholder="Mega Pharmacy" style="width:100%">
        </div>
        <div class="setting-row">
            <label>Slogan</label>
            <input id="setSlogan" placeholder="Your Health, Our Priority" style="width:100%">
        </div>
        <div class="setting-row">
            <label>Theme Color</label>
            <input type="color" id="setTheme" style="width:60px; height:40px; cursor:pointer;">
        </div>
        <hr style="margin: 20px 0; border: 0; border-top: 1px solid #eee;">
        
        <div class="setting-row">
            <label>Change Admin Password</label>
            <input id="setNewPass" type="password" placeholder="New Admin Password" style="width:100%">
        </div>
        
        <div class="setting-row">
            <label>Change Staff Password</label>
            <input id="setStaffPass" type="password" placeholder="New Staff Password" style="width:100%">
        </div>

        <button class="action" onclick="saveSettings()" style="width: 100%; margin-top: 10px;">Save All Changes</button>
    </div>
</div>

<script>
// --- DATA STORE ---
let users = [
    {username:"admin", password:"admin2026", role:"admin"},
    {username:"staff1", password:"staff001", role:"staff"}
];

let currentRole = "";
let inventory = JSON.parse(localStorage.getItem("inv_data") || "[]");
let salesHistory = JSON.parse(localStorage.getItem("sales_data") || "[]");
let activeBill = [];
let activeBillTotal = 0;
let editId = null;

// --- AUTH ---
function handleLogin() {
    let u = document.getElementById("userInp").value;
    let p = document.getElementById("passInp").value;
    let r = document.getElementById("roleInp").value;
    
    const savedAdminPass = localStorage.getItem("admin_password");
    const savedStaffPass = localStorage.getItem("staff_password");
    if(savedAdminPass) users[0].password = savedAdminPass;
    if(savedStaffPass) users[1].password = savedStaffPass;

    let user = users.find(x => x.username === (u === "admin" ? "admin" : "staff1") && x.password === p && x.role === r);
    
    if (!user) return alert("❌ Access Denied");
    
    currentRole = r;
    document.getElementById("loginScreen").style.display = "none";
    document.getElementById("navbar").style.display = "flex";
    if (currentRole === "staff") {
        ["navInv", "navRev", "navGraph", "navSet"].forEach(id => document.getElementById(id).style.display = "none");
    }
    showPage('inventory');
    refreshUI();
    loadSettings();
}

function logout() { location.reload(); }

function showPage(pageId) {
    document.querySelectorAll(".page").forEach(p => p.classList.remove("active"));
    document.getElementById(pageId).classList.add("active");
    if(pageId === "revenue") calculateRevenue();
    if(pageId === "graph") drawProfitGraph();
}

// --- INVENTORY LOGIC ---
function addMed() {
    const medData = {
        name: document.getElementById("medName").value,
        photo: document.getElementById("medPhoto").value || "https://images.unsplash.com/photo-1584308666744-24d5c474f2ae?w=100",
        cost: Number(document.getElementById("medCost").value),
        price: Number(document.getElementById("medPrice").value),
        qty: Number(document.getElementById("medQty").value),
        exp: document.getElementById("medExp").value
    };
    if(!medData.name || !medData.price) return alert("Fill required fields");
    if(editId) {
        let index = inventory.findIndex(m => m.id === editId);
        inventory[index] = { ...inventory[index], ...medData };
        editId = null;
        document.getElementById("medSubmitBtn").innerText = "Add Medicine";
        document.getElementById("cancelEditBtn").style.display = "none";
    } else {
        medData.id = Date.now();
        inventory.push(medData);
    }
    localStorage.setItem("inv_data", JSON.stringify(inventory));
    clearInputs();
    refreshUI();
}

function deleteMed(id) {
    if(confirm("Delete this medicine?")) {
        inventory = inventory.filter(m => m.id !== id);
        localStorage.setItem("inv_data", JSON.stringify(inventory));
        refreshUI();
    }
}

function editMed(id) {
    let m = inventory.find(x => x.id === id);
    editId = id;
    document.getElementById("medName").value = m.name;
    document.getElementById("medPhoto").value = m.photo;
    document.getElementById("medCost").value = m.cost;
    document.getElementById("medPrice").value = m.price;
    document.getElementById("medQty").value = m.qty;
    document.getElementById("medExp").value = m.exp;
    document.getElementById("medSubmitBtn").innerText = "Update Medicine";
    document.getElementById("cancelEditBtn").style.display = "inline-block";
}

function cancelEdit() {
    editId = null; clearInputs();
    document.getElementById("medSubmitBtn").innerText = "Add Medicine";
    document.getElementById("cancelEditBtn").style.display = "none";
}

function clearInputs() {
    ["medName", "medPhoto", "medCost", "medPrice", "medQty", "medExp"].forEach(id => document.getElementById(id).value = "");
}

function refreshUI() {
    const table = document.getElementById("invTableBody");
    const bSelect = document.getElementById("billMedSelect");
    const searchTerm = document.getElementById("invSearch").value.toLowerCase();
    
    table.innerHTML = ""; bSelect.innerHTML = "";
    const now = new Date();
    
    inventory.forEach(m => {
        if (!m.name.toLowerCase().includes(searchTerm)) return;

        let expDate = new Date(m.exp);
        let diff = Math.floor((expDate - now) / (1000 * 60 * 60 * 24));
        
        let rowClass = "";
        let statusText = "Good";
        
        if (diff < 0) {
            rowClass = "expired";
            statusText = "Expired";
        } else if (diff <= 7) {
            rowClass = "expiring";
            statusText = "Expiring Soon";
        } else if (m.qty <= 10) {
            rowClass = "low-stock";
            statusText = `<span class="badge badge-low">Low Stock</span>`;
        }
        
        table.innerHTML += `<tr class="${rowClass}">
            <td><img src="${m.photo}" class="thumb"></td>
            <td>${m.name}</td>
            <td>${m.cost}</td>
            <td>${m.price}</td>
            <td>${m.qty}</td>
            <td>${statusText}</td>
            <td>${m.exp}</td>
            <td>
                <button class="edit-btn" onclick="editMed(${m.id})">Edit</button>
                <button class="delete-btn" onclick="deleteMed(${m.id})">Delete</button>
            </td>
        </tr>`;
        
        if (m.qty > 0 && diff >= 0) {
            bSelect.innerHTML += `<option value="${m.id}">${m.name} (Rs ${m.price})</option>`;
        }
    });
}

// --- BILLING LOGIC ---
function addToBill() {
    let medId = document.getElementById("billMedSelect").value;
    let qty = Number(document.getElementById("billQty").value);
    let med = inventory.find(x => x.id == medId);
    if (!med || qty <= 0 || med.qty < qty) return alert("Check stock/quantity");
    med.qty -= qty;
    let total = qty * med.price;
    activeBill.push({ med, qty, total });
    activeBillTotal += total;
    document.getElementById("billItemsBody").innerHTML += `<tr><td>${med.name}</td><td>${med.price}</td><td>${qty}</td><td>${total}</td></tr>`;
    document.getElementById("billDisplayTotal").innerText = activeBillTotal;
    refreshUI();
}

function finalizeBill() {
    const cName = document.getElementById("custName").value;
    const cPhone = document.getElementById("custPhone").value;
    if (activeBill.length === 0) return alert("No items in bill");
    if (!cName) return alert("Enter customer name");
    
    document.getElementById("dispCustName").innerText = cName;
    document.getElementById("dispCustPhone").innerText = cPhone || "N/A";
    document.getElementById("invDate").innerText = new Date().toLocaleString();
    document.getElementById("invNum").innerText = "INV-" + Date.now().toString().slice(-6);
    
    activeBill.forEach(item => {
        salesHistory.push({
            id: Date.now() + Math.random(),
            customer: cName,
            name: item.med.name,
            revenue: item.total,
            cost: item.med.cost * item.qty,
            profit: (item.med.price - item.med.cost) * item.qty,
            date: new Date().toLocaleString()
        });
    });
    
    localStorage.setItem("sales_data", JSON.stringify(salesHistory));
    localStorage.setItem("inv_data", JSON.stringify(inventory));
    alert("✅ Bill Finalized. Inventory and Revenue updated.");
}

function resetBill() {
    activeBill = [];
    activeBillTotal = 0;
    document.getElementById("billItemsBody").innerHTML = "";
    document.getElementById("billDisplayTotal").innerText = "0";
    document.getElementById("custName").value = "";
    document.getElementById("custPhone").value = "";
    document.getElementById("dispCustName").innerText = "---";
    document.getElementById("dispCustPhone").innerText = "---";
    document.getElementById("invDate").innerText = "---";
    document.getElementById("invNum").innerText = "---";
    refreshUI();
}

// --- REVENUE LOGIC ---
function calculateRevenue() {
    let rev = 0, cost = 0;
    const ledgerTable = document.getElementById("salesLedgerBody");
    ledgerTable.innerHTML = "";

    salesHistory.forEach((s) => { 
        rev += s.revenue; 
        cost += s.cost; 
        
        ledgerTable.innerHTML += `
            <tr>
                <td>${s.date}</td>
                <td>${s.customer || 'Guest'}</td>
                <td>${s.name}</td>
                <td>${s.revenue}</td>
                <td style="color: var(--secondary); font-weight: bold;">+${s.profit}</td>
                <td><button class="delete-btn" onclick="deleteSale(${s.id})">Delete</button></td>
            </tr>
        `;
    });

    document.getElementById("revSales").innerText = rev;
    document.getElementById("revCosts").innerText = cost;
    document.getElementById("revProfit").innerText = rev - cost;
}

function deleteSale(saleId) {
    if(confirm("Are you sure you want to remove this sale record?")) {
        salesHistory = salesHistory.filter(s => s.id !== saleId);
        localStorage.setItem("sales_data", JSON.stringify(salesHistory));
        calculateRevenue();
    }
}

function drawProfitGraph() {
    const canvas = document.getElementById("profitCanvas");
    const ctx = canvas.getContext("2d");
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.font = "16px Arial";
    ctx.fillStyle = "#333";
    ctx.fillText("Profit Trends visualization is based on Sales Ledger data", 350, 200);
}

// --- SETTINGS LOGIC ---
function saveSettings() {
    const name = document.getElementById("setClinicName").value;
    const slogan = document.getElementById("setSlogan").value;
    const theme = document.getElementById("setTheme").value;
    const adminPass = document.getElementById("setNewPass").value;
    const staffPass = document.getElementById("setStaffPass").value;

    let s = { name, slogan, theme };
    localStorage.setItem("pharmacy_settings", JSON.stringify(s));
    
    if(adminPass.trim() !== "") {
        localStorage.setItem("admin_password", adminPass);
        users[0].password = adminPass;
    }
    
    if(staffPass.trim() !== "") {
        localStorage.setItem("staff_password", staffPass);
        users[1].password = staffPass;
    }

    loadSettings();
    alert("✅ Settings saved successfully!");
    document.getElementById("setNewPass").value = "";
    document.getElementById("setStaffPass").value = "";
}

function loadSettings() {
    let s = JSON.parse(localStorage.getItem("pharmacy_settings") || "{}");
    if(s.theme) document.documentElement.style.setProperty("--primary", s.theme);
    if(s.name) {
        document.getElementById("navBrand").innerText = "🏥 " + s.name;
        document.getElementById("invPharmacyName").innerText = s.name;
        document.getElementById("setClinicName").value = s.name;
    }
    if(s.slogan) {
        document.getElementById("invPharmacySlogan").innerText = s.slogan;
        document.getElementById("setSlogan").value = s.slogan;
    }
    if(s.theme) document.getElementById("setTheme").value = s.theme;
}

window.onload = loadSettings;
</script>
</body>
</html>
