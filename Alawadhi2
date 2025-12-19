<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>نظام إدارة علاقات العملاء (CRM)</title>
    <style>
        body { font-family: Arial, sans-serif; direction: rtl; margin: 0; background-color: #f4f4f4; }
        h2 { color: #2c3e50; }
        table { width: 100%; border-collapse: collapse; margin-bottom: 30px; background: #fff; }
        th, td { border: 1px solid #ccc; padding: 8px; text-align: center; }
        th { background-color: #3498db; color: white; }
        input, select, button { margin: 5px; padding: 5px; }
        .section { margin-bottom: 50px; background: #eaeaea; padding: 20px; border-radius: 8px; }
        .form-group { margin-bottom: 10px; }
        .report { background: #dff0d8; padding: 15px; border-radius: 8px; }
        header { 
            text-align:center; 
            position:fixed; 
            top:0; right:0; left:0; 
            background:#f4f4f4; 
            padding:15px; 
            box-shadow:0 2px 5px rgba(0,0,0,0.2); 
            z-index:1000;
        }
        body { margin-top: 180px; }
    </style>
</head>
<body>

<header>
    <h1 style="color:#2c3e50; margin:0;">مؤسسة العواضي للتجارة</h1>
    <h3 style="color:#555; margin:0;">صنعاء - دار سلم</h3>
    <hr style="margin-top:15px;">
    <h2 style="color:#2c3e50;">نظام إدارة علاقات العملاء (CRM)</h2>
</header>

<div class="section">
    <h2>جدول العملاء</h2>
    <div class="form-group">
        <input type="text" id="clientId" placeholder="رقم العميل">
        <input type="text" id="clientName" placeholder="اسم العميل">
        <input type="text" id="clientPhone" placeholder="الجوال">
        <input type="text" id="clientAddress" placeholder="العنوان">
        <input type="email" id="clientEmail" placeholder="البريد">
        <input type="text" id="clientNotes" placeholder="ملاحظات">
        <button onclick="addClient()">إضافة</button>
    </div>
    <table id="clientsTable">
        <thead>
            <tr>
                <th>رقم العميل</th><th>اسم العميل</th><th>الجوال</th><th>العنوان</th><th>البريد</th><th>ملاحظات</th><th>إجراء</th>
            </tr>
        </thead>
        <tbody></tbody>
    </table>
</div>

<div class="section">
    <h2>جدول الزيارات</h2>
    <div class="form-group">
        <input type="text" id="visitId" placeholder="رقم الزيارة">
        <input type="date" id="visitDate">
        <input type="text" id="visitClient" placeholder="العميل">
        <input type="text" id="visitType" placeholder="نوع الزيارة">
        <input type="text" id="visitResult" placeholder="نتيجة الزيارة">
        <input type="text" id="visitOrder" placeholder="رقم الطلب">
        <input type="text" id="visitNotes" placeholder="ملاحظات">
        <button onclick="addVisit()">إضافة</button>
    </div>
    <table id="visitsTable">
        <thead>
            <tr>
                <th>رقم الزيارة</th><th>التاريخ</th><th>العميل</th><th>نوع الزيارة</th><th>نتيجة الزيارة</th><th>رقم الطلب</th><th>ملاحظات</th><th>إجراء</th>
            </tr>
        </thead>
        <tbody></tbody>
    </table>
</div>

<div class="section">
    <h2>جدول الطلبات</h2>
    <div class="form-group">
        <input type="text" id="orderId" placeholder="رقم الطلب">
        <input type="date" id="orderDate">
        <input type="text" id="orderClient" placeholder="العميل">
        <input type="text" id="orderStatus" placeholder="حالة الطلب">
        <input type="number" id="orderAmount" placeholder="مبلغ الطلب">
        <input type="text" id="paymentType" placeholder="نوع السداد">
        <input type="date" id="dueDate">
        <input type="number" id="paidAmount" placeholder="المبلغ المسدد">
        <input type="number" id="remainingAmount" placeholder="المتبقي">
        <button onclick="addOrder()">إضافة</button>
    </div>
    <table id="ordersTable">
        <thead>
            <tr>
                <th>رقم الطلب</th><th>التاريخ</th><th>العميل</th><th>حالة الطلب</th><th>مبلغ الطلب</th><th>نوع السداد</th><th>تاريخ الاستحقاق</th><th>المسدد</th><th>المتبقي</th><th>إجراء</th>
            </tr>
        </thead>
        <tbody></tbody>
    </table>
</div>

<div class="section">
    <h2>تفاصيل الطلب</h2>
    <div class="form-group">
        <input type="text" id="detailOrderId" placeholder="رقم الطلب">
        <input type="text" id="itemName" placeholder="اسم الصنف">
        <input type="number" id="itemQty" placeholder="الكمية">
        <input type="number" id="itemPrice" placeholder="السعر">
        <button onclick="addDetail()">إضافة</button>
    </div>
    <table id="detailsTable">
        <thead>
            <tr>
                <th>رقم الطلب</th><th>اسم الصنف</th><th>الكمية</th><th>السعر</th><th>الإجمالي</th><th>إجراء</th>
            </tr>
        </thead>
        <tbody></tbody>
    </table>
</div>

<div class="section report">
    <h2>📊 شاشة التقارير</h2>
    <p>سيتم عرض التقارير هنا لاحقًا (مثل إجمالي المبيعات حسب العميل، الطلبات حسب الحالة، الزيارات حسب التاريخ).</p>
</div>

<script>
    function addClient() {
        let table = document.getElementById("clientsTable").getElementsByTagName('tbody')[0];
        let row = table.insertRow();
        ["clientId", "clientName", "clientPhone", "clientAddress", "clientEmail", "clientNotes"].forEach(id => {
            let cell = row.insertCell();
            cell.innerText = document.getElementById(id).value;
        });
        let action = row.insertCell();
        action.innerHTML = '<button onclick="this.parentElement.parentElement.remove()">🗑️</button>';
    }

    function addVisit() {
        let table = document.getElementById("visitsTable").getElementsByTagName('tbody')[0];
        let row = table.insertRow();
        ["visitId", "visitDate", "visitClient", "visitType", "visitResult", "visitOrder", "visitNotes"].forEach(id => {
            let cell = row.insertCell();
            cell.innerText = document.getElementById(id).value;
        });
        let action = row.insertCell();
        action.innerHTML = '<button onclick="this.parentElement.parentElement.remove()">🗑️</button>';
    }

    function addOrder() {
        let table = document.getElementById("ordersTable").getElementsByTagName('tbody')[0];
        let row = table.insertRow();
        ["orderId", "orderDate", "orderClient", "orderStatus", "orderAmount", "paymentType", "dueDate", "paidAmount", "remainingAmount"].forEach(id => {
            let cell = row.insertCell();
