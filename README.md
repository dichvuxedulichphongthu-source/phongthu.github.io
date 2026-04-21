[index (2).html](https://github.com/user-attachments/files/26917435/index.2.html)
# phongthu.github.io
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Đặt Xe Du Lịch Đà Nẵng - Hội An - Huế</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #f8fafc, #e2e8f0);
      color: #1e293b;
    }
    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 24px;
    }
    .hero {
      background: linear-gradient(135deg, #0f172a, #1d4ed8);
      color: white;
      border-radius: 22px;
      padding: 28px;
      box-shadow: 0 18px 50px rgba(15, 23, 42, 0.28);
      margin-bottom: 22px;
    }
    .hero h1 { margin: 0 0 10px; font-size: 32px; }
    .hero p { margin: 6px 0; opacity: 0.95; }
    .contact-badges {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-top: 14px;
    }
    .badge {
      background: rgba(255,255,255,0.14);
      border: 1px solid rgba(255,255,255,0.2);
      padding: 10px 14px;
      border-radius: 999px;
      font-size: 14px;
    }
    .grid {
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 22px;
    }
    .card {
      background: white;
      border-radius: 20px;
      padding: 22px;
      box-shadow: 0 12px 35px rgba(15, 23, 42, 0.08);
      margin-bottom: 22px;
    }
    h2 {
      margin-top: 0;
      font-size: 24px;
      color: #0f172a;
    }
    .row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
      margin-bottom: 14px;
    }
    .row-1 {
      display: grid;
      grid-template-columns: 1fr;
      gap: 14px;
      margin-bottom: 14px;
    }
    label {
      display: block;
      font-weight: 700;
      margin-bottom: 8px;
      font-size: 14px;
    }
    input, select, textarea {
      width: 100%;
      padding: 12px 14px;
      border-radius: 12px;
      border: 1px solid #cbd5e1;
      font-size: 15px;
      background: #fff;
    }
    textarea {
      min-height: 96px;
      resize: vertical;
    }
    .hint {
      font-size: 12px;
      color: #64748b;
      margin-top: 6px;
      line-height: 1.6;
    }
    .subline {
      font-size: 14px;
      color: #334155;
      line-height: 1.6;
    }
    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 16px;
    }
    button, .btn {
      border: none;
      background: #1d4ed8;
      color: white;
      padding: 12px 16px;
      border-radius: 12px;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }
    button.secondary, .btn.secondary {
      background: #0f172a;
    }
    button.light, .btn.light {
      background: #e2e8f0;
      color: #0f172a;
    }
    .call-now {
      background: #16a34a;
      min-width: 180px;
    }
    .price-box {
      background: #f8fafc;
      border: 1px dashed #93c5fd;
      border-radius: 16px;
      padding: 18px;
      margin-top: 12px;
    }
    .mini-title {
      font-size: 13px;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: #64748b;
      margin-bottom: 8px;
    }
    .price {
      font-size: 34px;
      font-weight: 800;
      color: #16a34a;
      margin: 8px 0;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 10px;
      border-radius: 14px;
      overflow: hidden;
    }
    th, td {
      padding: 12px 10px;
      border-bottom: 1px solid #e2e8f0;
      text-align: left;
      font-size: 14px;
      vertical-align: top;
    }
    th {
      background: #eff6ff;
      color: #1e3a8a;
      position: sticky;
      top: 0;
      z-index: 1;
    }
    tr:hover td {
      background: #f8fafc;
    }
    .route-table tbody tr {
      cursor: pointer;
    }
    .route-table tbody tr.active td {
      background: #dbeafe;
      font-weight: 700;
    }
    .table-wrap {
      max-height: 540px;
      overflow: auto;
      border: 1px solid #e2e8f0;
      border-radius: 14px;
    }
    .summary {
      background: #f8fafc;
      border-radius: 16px;
      padding: 14px;
      border: 1px solid #e2e8f0;
      margin-top: 16px;
      white-space: pre-line;
      line-height: 1.6;
    }
    .confirm-box {
      background: #ecfdf5;
      border: 1px solid #86efac;
      border-radius: 16px;
      padding: 16px;
      margin-top: 16px;
    }
    .confirm-box.pending {
      background: #fff7ed;
      border-color: #fdba74;
    }
    .confirm-title {
      font-size: 18px;
      font-weight: 800;
      color: #166534;
      margin-bottom: 8px;
    }
    .confirm-box.pending .confirm-title {
      color: #9a3412;
    }
    .confirm-meta {
      font-size: 14px;
      line-height: 1.7;
      color: #334155;
      white-space: pre-line;
    }
    .checkline {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      margin-top: 8px;
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 12px;
      padding: 12px 14px;
    }
    .checkline input {
      width: 18px;
      height: 18px;
      margin-top: 2px;
    }
    .bank-box {
      margin-top: 14px;
      text-align: left;
      background: white;
      border-radius: 14px;
      padding: 14px;
      border: 1px solid #e2e8f0;
    }
    .qr-payment {
      text-align: center;
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 18px;
      padding: 16px;
      margin-top: 14px;
    }
    .qr-payment img {
      width: 100%;
      max-width: 300px;
      display: block;
      margin: 12px auto;
      border-radius: 16px;
      background: #fff;
      padding: 8px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.08);
    }
    .footer {
      text-align: center;
      font-size: 13px;
      color: #64748b;
      margin-top: 20px;
      padding-bottom: 24px;
    }
    @media (max-width: 960px) {
      .grid { grid-template-columns: 1fr; }
      .row { grid-template-columns: 1fr; }
      .hero h1 { font-size: 26px; }
      .price { font-size: 28px; }
    }
  </style>
</head>
<body>
  <div class="container">
    <section class="hero">
      <h1>Đặt Xe Du Lịch Đà Nẵng - Hội An - Huế</h1>
      <p>Dùng ngay để nhận đơn đặt xe, chọn bảng giá theo tuyến và hình thức chuyến 1 chiều / 2 chiều / theo gói.</p>
      <p><strong>Thanh toán: VPBank - LE PHONG - 79791990</strong></p>
      <div class="contact-badges">
        <div class="badge">Hotline / Zalo / WhatsApp: 0901.29.24.29</div>
        <div class="badge">Messenger: m.me/dulichgiaredananghoian1</div>
        <div class="badge">Email: dichvuxedulichphongthu@gmail.com</div>
        <div class="badge">Ngân hàng VPBank - STK: 79791990 - LE PHONG</div>
      </div>
    </section>

    <div class="grid">
      <div>
        <section class="card">
          <h2>Thông tin đặt xe</h2>

          <div class="row">
            <div>
              <label>Họ và tên khách</label>
              <input id="customerName" type="text" placeholder="Nhập họ tên khách" />
            </div>
            <div>
              <label>Số điện thoại</label>
              <input id="phone" type="text" placeholder="Nhập số điện thoại" />
            </div>
          </div>

          <div class="row">
            <div>
              <label>Ngày sử dụng</label>
              <input id="serviceDate" type="date" />
            </div>
            <div>
              <label>Giờ đón</label>
              <input id="pickupTime" type="time" />
            </div>
          </div>

          <div class="row">
            <div>
              <label>Tuyến đường / dịch vụ</label>
              <select id="routeSelect"></select>
            </div>
            <div>
              <label>Hình thức chuyến</label>
              <select id="tripTypeSelect"></select>
              <div class="hint">Chọn 1 chiều, 2 chiều hoặc theo gói theo từng tuyến.</div>
            </div>
          </div>

          <div class="row">
            <div>
              <label>Loại xe</label>
              <select id="carType">
                <option value="4">4 chỗ</option>
                <option value="7">7 chỗ</option>
                <option value="16">16 chỗ</option>
              </select>
            </div>
            <div>
              <label>Số lượng khách</label>
              <input id="passengers" type="number" min="1" placeholder="Ví dụ: 4" />
            </div>
          </div>

          <div class="row">
            <div>
              <label>Điểm đón</label>
              <input id="pickup" type="text" placeholder="Ví dụ: Sân bay Đà Nẵng" />
            </div>
            <div>
              <label>Điểm trả</label>
              <input id="dropoff" type="text" placeholder="Ví dụ: Khách sạn tại Hội An" />
            </div>
          </div>

          <div class="row">
            <div>
              <label>Tên tuyến đã chọn</label>
              <input id="routeName" type="text" readonly />
            </div>
            <div>
              <label>Lộ trình</label>
              <input id="routePath" type="text" readonly />
            </div>
          </div>

          <div class="row-1">
            <div>
              <label>Ghi chú thêm</label>
              <textarea id="notes" placeholder="Ví dụ: Có trẻ em, cần ghế em bé, nhiều hành lý, lịch trình riêng..."></textarea>
            </div>
          </div>

          <div class="row">
            <div>
              <label>Trạng thái đơn</label>
              <select id="bookingStatus">
                <option value="Khách mới gửi yêu cầu">Khách mới gửi yêu cầu</option>
                <option value="Admin đã xác nhận">Admin đã xác nhận</option>
                <option value="Đã cọc">Đã cọc</option>
              </select>
            </div>
            <div>
              <label>Tiền cọc (VNĐ)</label>
              <input id="depositAmount" type="number" min="100000" step="1000" placeholder="Tiền cọc tối thiểu 100.000 VNĐ" />
              <div class="hint">Tiền cọc tối thiểu: 100.000 VNĐ.</div>
            </div>
          </div>

          <div class="row">
            <div>
              <label>Tên admin xác nhận</label>
              <input id="confirmPerson" type="text" placeholder="Ví dụ: Admin Phong Thu" />
            </div>
            <div>
              <label>Mã đặt xe</label>
              <input id="bookingCode" type="text" readonly />
            </div>
          </div>

          <div class="row-1">
            <div>
              <label>Ghi chú từ admin</label>
              <textarea id="adminNote" placeholder="Ví dụ: Xe đã giữ chỗ, tài xế sẽ liên hệ trước 15 phút..."></textarea>
            </div>
          </div>

          <div class="price-box">
            <div class="mini-title">Giá theo bảng dịch vụ</div>
            <div class="price" id="selectedPrice">0 VNĐ</div>
            <div class="subline" id="selectedPriceLine">Chọn tuyến, hình thức chuyến và loại xe để xem giá.</div>
          </div>

          <div class="checkline">
            <input id="confirmCheck" type="checkbox" />
            <div>
              <strong>Admin xác nhận thông tin đặt xe</strong><br>
              Tôi xác nhận thông tin đón, trả, tuyến đường, hình thức chuyến và loại xe đã được admin kiểm tra và chốt với khách hàng.
            </div>
          </div>

          <div class="actions">
            <button type="button" onclick="generateBookingInfo()">Tạo nội dung đặt xe</button>
            <button type="button" class="secondary" onclick="submitBookingRequest()">Khách gửi yêu cầu</button>
            <button type="button" class="secondary" onclick="confirmBooking()">Admin xác nhận đơn</button>
            <button type="button" class="secondary" onclick="copySummary()">Sao chép nội dung</button>
            <button type="button" class="light" onclick="window.print()">In / Xuất PDF</button>
          </div>

          <div class="summary" id="summaryBox">Thông tin đặt xe sẽ hiển thị ở đây.</div>
          <div class="confirm-box pending" id="confirmBox">
            <div class="confirm-title">Chưa có xác nhận từ admin</div>
            <div class="confirm-meta" id="confirmInfo">Khách có thể gửi yêu cầu trước. Sau đó admin kiểm tra và bấm “Admin xác nhận đơn” để chốt đơn.</div>
          </div>
        </section>

        <section class="card">
          <h2>Bảng giá dịch vụ</h2>
          <div class="subline">Đã cập nhật theo file Excel bạn gửi và có thêm cột hình thức chuyến 1 chiều / 2 chiều / theo gói.</div>
          <div class="table-wrap">
            <table class="route-table" id="routeTablePicker">
              <thead>
                <tr>
                  <th>STT</th>
                  <th>Nhóm tuyến</th>
                  <th>Tên tuyến</th>
                  <th>Lộ trình</th>
                  <th>Hình thức</th>
                  <th>4 chỗ</th>
                  <th>7 chỗ</th>
                  <th>16 chỗ</th>
                </tr>
              </thead>
              <tbody></tbody>
            </table>
          </div>
          <div class="hint">Bấm vào dòng bất kỳ để chọn nhanh đúng tuyến và đúng hình thức chuyến.</div>
        </section>
      </div>

      <div>
        <section class="card">
          <h2>Thanh toán & liên hệ nhanh</h2>

          <div class="bank-box" style="margin-top:10px;">
            <div class="mini-title">Liên hệ</div>
            <div><strong>Hotline / Zalo / WhatsApp:</strong> 0901.29.24.29</div>
            <div><strong>Messenger:</strong> m.me/dulichgiaredananghoian1</div>
            <div><strong>Email:</strong> dichvuxedulichphongthu@gmail.com</div>
          </div>

          <div class="bank-box">
            <div class="mini-title">Ngân hàng thanh toán</div>
            <div><strong>Ngân hàng:</strong> VPBank</div>
            <div><strong>Chủ tài khoản:</strong> LE PHONG</div>
            <div><strong>Số tài khoản:</strong> 79791990</div>
            <div><strong>Nội dung chuyển khoản tham khảo:</strong> <span id="transferContent">DAT XE</span></div>
          </div>

          <div class="qr-payment">
            <div class="mini-title">Mã QR thanh toán</div>
            <div class="subline">Quét mã để thanh toán đến VPBank - LE PHONG - 79791990</div>
            <img id="paymentQrImage" alt="QR thanh toán VPBank" src="data:image/jpeg;base64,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" />
            <div class="hint">Dùng QR để thanh toán nhanh. Số tiền thanh toán theo dòng giá đã chọn trong bảng dịch vụ.</div>
          </div>

          <div class="bank-box">
            <div class="mini-title">Chia sẻ nhanh</div>
            <div class="actions" style="margin-top:0;">
              <a id="hotlineBtn" class="btn call-now" href="tel:0901292429">Gọi ngay hotline</a>
              <button type="button" id="zaloBtn" class="btn secondary" onclick="sendViaZalo()">Gửi qua Zalo</button>
              <button type="button" id="messengerBtn" class="btn secondary" onclick="sendViaMessenger()">Gửi qua Messenger</button>
              <a id="whatsappBtn" class="btn secondary" target="_blank" rel="noopener noreferrer">WhatsApp</a>
              <a id="emailBtn" class="btn light" target="_blank" rel="noopener noreferrer">Gmail</a>
            </div>
            <div class="hint">Khi bấm Zalo hoặc Messenger, nội dung đặt xe sẽ được sao chép để bạn dán gửi ngay.</div>
          </div>
        </section>
      </div>
    </div>

    <div class="footer">Website biểu mẫu đặt xe dùng trực tiếp bằng file HTML. Có thể gửi khách qua Zalo, Messenger, WhatsApp hoặc email.</div>
  </div>

  <script>
    const PRICING_ROWS = [{"stt": 1, "group": "Đưa đón", "routeName": "Sân bay - KS Đà Nẵng", "routePath": "Sân Bay → Khách Sạn Đà Nẵng", "tripType": "1 chiều", "prices": {"4": 100000, "7": 130000, "16": 300000}, "rawNote": "Một chiều"}, {"stt": 2, "group": "Đưa đón", "routeName": "Bến xe - KS Đà Nẵng", "routePath": "Bến Xe → Khách Sạn Đà Nẵng", "tripType": "1 chiều", "prices": {"4": 130000, "7": 180000, "16": 350000}, "rawNote": "Một chiều"}, {"stt": 3, "group": "Liên tuyến", "routeName": "Đà Nẵng - Phố Cổ Hội An", "routePath": "Đà Nẵng → Phố Cổ Hội An", "tripType": "1 chiều", "prices": {"4": 230000, "7": 270000, "16": 400000}, "rawNote": "Một chiều"}, {"stt": 4, "group": "Liên tuyến", "routeName": "Đà Nẵng - Vinpearl Nam Hội An", "routePath": "Đà Nẵng → Vinpearl Nam Hội An", "tripType": "1 chiều", "prices": {"4": 400000, "7": 450000, "16": 550000}, "rawNote": "Một chiều"}, {"stt": 5, "group": "Liên tuyến", "routeName": "Đà Nẵng - Vinpearl Nam Hội An", "routePath": "Đà Nẵng → Vinpearl Nam Hội An", "tripType": "2 chiều", "prices": {"4": 750000, "7": 850000, "16": 1100000}, "rawNote": "Hai chiều"}, {"stt": 6, "group": "Tham quan", "routeName": "Đà Nẵng - Bà Nà Hill", "routePath": "Đà Nẵng → Bà Nà Hill", "tripType": "1 chiều", "prices": {"4": 300000, "7": 350000, "16": 450000}, "rawNote": "Một chiều"}, {"stt": 7, "group": "Tham quan", "routeName": "Đà Nẵng - Bà Nà Hill", "routePath": "Đà Nẵng → Bà Nà Hill", "tripType": "2 chiều", "prices": {"4": 550000, "7": 650000, "16": 900000}, "rawNote": "Hai chiều"}, {"stt": 8, "group": "Tham quan", "routeName": "Đà Nẵng - Núi Thần Tài", "routePath": "Đà Nẵng → Núi Thần Tài", "tripType": "1 chiều", "prices": {"4": 350000, "7": 400000, "16": 550000}, "rawNote": "Một chiều"}, {"stt": 9, "group": "Tham quan", "routeName": "Đà Nẵng - Núi Thần Tài", "routePath": "Đà Nẵng → Núi Thần Tài", "tripType": "2 chiều", "prices": {"4": 650000, "7": 750000, "16": 1100000}, "rawNote": "Hai chiều"}, {"stt": 10, "group": "Tham quan", "routeName": "Đà Nẵng - Ngũ Hành Sơn", "routePath": "Đà Nẵng → Ngũ Hành Sơn", "tripType": "1 chiều", "prices": {"4": 150000, "7": 200000, "16": 250000}, "rawNote": "Một chiều"}, {"stt": 11, "group": "Tham quan", "routeName": "Đà Nẵng - Ngũ Hành Sơn", "routePath": "Đà Nẵng → Ngũ Hành Sơn", "tripType": "2 chiều", "prices": {"4": 250000, "7": 300000, "16": 500000}, "rawNote": "Hai chiều"}, {"stt": 12, "group": "Tham quan", "routeName": "Đà Nẵng - Chùa Linh Ứng", "routePath": "Đà Nẵng → Chùa Linh Ứng", "tripType": "1 chiều", "prices": {"4": 150000, "7": 200000, "16": 250000}, "rawNote": "Một chiều"}, {"stt": 13, "group": "Tham quan", "routeName": "Đà Nẵng - Chùa Linh Ứng", "routePath": "Đà Nẵng → Chùa Linh Ứng", "tripType": "2 chiều", "prices": {"4": 250000, "7": 300000, "16": 500000}, "rawNote": "Hai chiều"}, {"stt": 14, "group": "Tham quan", "routeName": "Đà Nẵng - Thánh Địa Mỹ Sơn", "routePath": "Đà Nẵng → Thánh Địa Mỹ Sơn", "tripType": "1 chiều", "prices": {"4": 450000, "7": 500000, "16": 600000}, "rawNote": "Một chiều"}, {"stt": 15, "group": "Tham quan", "routeName": "Đà Nẵng - Thánh Địa Mỹ Sơn", "routePath": "Đà Nẵng → Thánh Địa Mỹ Sơn", "tripType": "2 chiều", "prices": {"4": 800000, "7": 900000, "16": 1200000}, "rawNote": "Hai chiều"}, {"stt": 16, "group": "Liên tuyến", "routeName": "Hội An - Vinpearl Nam Hội An", "routePath": "Phố Cổ Hội An → Vinpearl Nam Hội An", "tripType": "1 chiều", "prices": {"4": 200000, "7": 250000, "16": 350000}, "rawNote": "Một chiều"}, {"stt": 17, "group": "Liên tuyến", "routeName": "Hội An - Vinpearl Nam Hội An", "routePath": "Phố Cổ Hội An → Vinpearl Nam Hội An", "tripType": "2 chiều", "prices": {"4": 350000, "7": 450000, "16": 600000}, "rawNote": "Hai chiều"}, {"stt": 18, "group": "Tham quan", "routeName": "Hội An - Bà Nà Hill", "routePath": "Phố Cổ Hội An → Bà Nà Hill", "tripType": "1 chiều", "prices": {"4": 500000, "7": 550000, "16": 600000}, "rawNote": "Một chiều"}, {"stt": 19, "group": "Tham quan", "routeName": "Hội An - Bà Nà Hill", "routePath": "Phố Cổ Hội An → Bà Nà Hill", "tripType": "2 chiều", "prices": {"4": 900000, "7": 1000000, "16": 1200000}, "rawNote": "Hai chiều"}, {"stt": 20, "group": "Tham quan", "routeName": "Hội An - Núi Thần Tài", "routePath": "Phố Cổ Hội An → Núi Thần Tài", "tripType": "1 chiều", "prices": {"4": 550000, "7": 650000, "16": 700000}, "rawNote": "Một chiều"}, {"stt": 21, "group": "Tham quan", "routeName": "Hội An - Núi Thần Tài", "routePath": "Phố Cổ Hội An → Núi Thần Tài", "tripType": "2 chiều", "prices": {"4": 1000000, "7": 1100000, "16": 1400000}, "rawNote": "Hai chiều"}, {"stt": 22, "group": "Tham quan", "routeName": "Hội An - Chùa Linh Ứng", "routePath": "Phố Cổ Hội An → Chùa Linh Ứng", "tripType": "1 chiều", "prices": {"4": 350000, "7": 400000, "16": 450000}, "rawNote": "Một chiều"}, {"stt": 23, "group": "Tham quan", "routeName": "Hội An - Chùa Linh Ứng", "routePath": "Phố Cổ Hội An → Chùa Linh Ứng", "tripType": "2 chiều", "prices": {"4": 600000, "7": 700000, "16": 900000}, "rawNote": "Hai chiều"}, {"stt": 24, "group": "Tham quan", "routeName": "Hội An - Ngũ Hành Sơn", "routePath": "Phố Cổ Hội An → Ngũ Hành Sơn", "tripType": "1 chiều", "prices": {"4": 250000, "7": 300000, "16": 400000}, "rawNote": "Một chiều"}, {"stt": 25, "group": "Tham quan", "routeName": "Hội An - Ngũ Hành Sơn", "routePath": "Phố Cổ Hội An → Ngũ Hành Sơn", "tripType": "2 chiều", "prices": {"4": 450000, "7": 550000, "16": 750000}, "rawNote": "Hai chiều"}, {"stt": 26, "group": "Tham quan", "routeName": "Hội An - Rừng Dừa Bảy Mẫu", "routePath": "Phố Cổ Hội An → Rừng Dừa Bảy Mẫu", "tripType": "1 chiều", "prices": {"4": 100000, "7": 120000, "16": 180000}, "rawNote": "Một chiều"}, {"stt": 27, "group": "Tham quan", "routeName": "Hội An - Rừng Dừa Bảy Mẫu", "routePath": "Phố Cổ Hội An → Rừng Dừa Bảy Mẫu", "tripType": "2 chiều", "prices": {"4": 200000, "7": 240000, "16": 350000}, "rawNote": "Hai chiều"}, {"stt": 28, "group": "Liên tỉnh", "routeName": "Đà Nẵng - Huế City", "routePath": "Đà Nẵng → Huế City", "tripType": "1 chiều", "prices": {"4": 1700000, "7": 1900000, "16": 2400000}, "rawNote": "Một chiều"}, {"stt": 29, "group": "Liên tỉnh", "routeName": "Hội An - Huế City", "routePath": "Hội An → Huế City", "tripType": "1 chiều", "prices": {"4": 1800000, "7": 2000000, "16": 2600000}, "rawNote": "Một chiều"}, {"stt": 30, "group": "City Tour", "routeName": "City Tour 3 tiếng", "routePath": "Tối thiểu 3 tiếng / giới hạn 50km", "tripType": "Theo gói", "prices": {"4": 120000, "7": 150000, "16": 200000}, "rawNote": "Theo gói"}, {"stt": 31, "group": "City Tour", "routeName": "City Tour ngày", "routePath": "12 tiếng / giới hạn 100km", "tripType": "Theo gói", "prices": {"4": 1200000, "7": 1400000, "16": 1600000}, "rawNote": "Theo gói"}];

    const routeSelect = document.getElementById('routeSelect');
    const tripTypeSelect = document.getElementById('tripTypeSelect');
    const carType = document.getElementById('carType');
    const transferContent = document.getElementById('transferContent');
    const summaryBox = document.getElementById('summaryBox');
    const whatsappBtn = document.getElementById('whatsappBtn');
    const emailBtn = document.getElementById('emailBtn');
    const zaloBtn = document.getElementById('zaloBtn');
    const messengerBtn = document.getElementById('messengerBtn');
    const routeNameInput = document.getElementById('routeName');
    const routePathInput = document.getElementById('routePath');
    const bookingStatus = document.getElementById('bookingStatus');
    const depositAmount = document.getElementById('depositAmount');
    const confirmPerson = document.getElementById('confirmPerson');
    const bookingCode = document.getElementById('bookingCode');
    const confirmCheck = document.getElementById('confirmCheck');
    const confirmBox = document.getElementById('confirmBox');
    const confirmInfo = document.getElementById('confirmInfo');
    const adminNote = document.getElementById('adminNote');
    const selectedPrice = document.getElementById('selectedPrice');
    const selectedPriceLine = document.getElementById('selectedPriceLine');

    function formatCurrency(value) {
      return new Intl.NumberFormat('vi-VN').format(Number(value || 0)) + ' VNĐ';
    }

    function createBookingCode() {
      const now = new Date();
      const y = now.getFullYear();
      const m = String(now.getMonth() + 1).padStart(2, '0');
      const d = String(now.getDate()).padStart(2, '0');
      const h = String(now.getHours()).padStart(2, '0');
      const min = String(now.getMinutes()).padStart(2, '0');
      return `DX${y}${m}${d}-${h}${min}`;
    }

    function formatDateTimeNow() {
      return new Date().toLocaleString('vi-VN');
    }

    function getUniqueRoutes() {
      const seen = new Map();
      PRICING_ROWS.forEach((row) => {
        if (!seen.has(row.routeName)) {
          seen.set(row.routeName, row);
        }
      });
      return Array.from(seen.values());
    }

    function getSelectedRouteName() {
      return routeSelect.value;
    }

    function getRowsForRoute(routeName) {
      return PRICING_ROWS.filter((row) => row.routeName === routeName);
    }

    function getSelectedPricingRow() {
      const routeName = getSelectedRouteName();
      const tripType = tripTypeSelect.value;
      return PRICING_ROWS.find((row) => row.routeName === routeName && row.tripType === tripType) || null;
    }

    function populateRouteOptions() {
      const uniqueRoutes = getUniqueRoutes();
      routeSelect.innerHTML = '';
      uniqueRoutes.forEach((row) => {
        const option = document.createElement('option');
        option.value = row.routeName;
        option.textContent = row.routeName;
        routeSelect.appendChild(option);
      });
    }

    function populateTripTypeOptions() {
      const routeName = getSelectedRouteName();
      const rows = getRowsForRoute(routeName);
      const currentValue = tripTypeSelect.value;
      tripTypeSelect.innerHTML = '';
      rows.forEach((row) => {
        const option = document.createElement('option');
        option.value = row.tripType;
        option.textContent = row.tripType;
        tripTypeSelect.appendChild(option);
      });
      const hasCurrent = rows.some((row) => row.tripType === currentValue);
      if (hasCurrent) {
        tripTypeSelect.value = currentValue;
      }
    }

    function renderPricingTable() {
      const tbody = document.querySelector('#routeTablePicker tbody');
      tbody.innerHTML = '';
      PRICING_ROWS.forEach((row) => {
        const tr = document.createElement('tr');
        tr.dataset.routeName = row.routeName;
        tr.dataset.tripType = row.tripType;
        tr.innerHTML = `
          <td>${row.stt}</td>
          <td>${row.group}</td>
          <td>${row.routeName}</td>
          <td>${row.routePath}</td>
          <td>${row.tripType}</td>
          <td>${new Intl.NumberFormat('vi-VN').format(row.prices['4'])}</td>
          <td>${new Intl.NumberFormat('vi-VN').format(row.prices['7'])}</td>
          <td>${new Intl.NumberFormat('vi-VN').format(row.prices['16'])}</td>
        `;
        tr.addEventListener('click', function () {
          routeSelect.value = row.routeName;
          populateTripTypeOptions();
          tripTypeSelect.value = row.tripType;
          handleSelectionChange();
          generateBookingInfo();
        });
        tbody.appendChild(tr);
      });
    }

    function updateActiveTableRow() {
      const selectedRow = getSelectedPricingRow();
      const rows = document.querySelectorAll('#routeTablePicker tbody tr');
      rows.forEach((row) => row.classList.remove('active'));
      if (!selectedRow) return;
      const active = document.querySelector(`#routeTablePicker tbody tr[data-route-name="${CSS.escape(selectedRow.routeName)}"][data-trip-type="${CSS.escape(selectedRow.tripType)}"]`);
      if (active) active.classList.add('active');
    }

    function buildTransferContent() {
      const name = (document.getElementById('customerName').value || '').trim() || 'KHACH';
      const shortName = name.toUpperCase().replace(/\s+/g, ' ').slice(0, 20);
      return `DAT XE ${shortName}`;
    }

    function updateTransferContent() {
      transferContent.textContent = buildTransferContent();
    }

    function updateSelectedRouteInfo() {
      const row = getSelectedPricingRow();
      if (!row) {
        routeNameInput.value = '';
        routePathInput.value = '';
        selectedPrice.textContent = '0 VNĐ';
        selectedPriceLine.textContent = 'Chọn tuyến, hình thức chuyến và loại xe để xem giá.';
        return;
      }
      routeNameInput.value = row.routeName;
      routePathInput.value = row.routePath;
      const carLabel = carType.options[carType.selectedIndex].text;
      const amount = row.prices[carType.value] || 0;
      selectedPrice.textContent = formatCurrency(amount);
      selectedPriceLine.textContent = `${row.group} • ${row.tripType} • ${carLabel}`;
      updateActiveTableRow();
    }

    function handleSelectionChange() {
      populateTripTypeOptions();
      updateTransferContent();
      updateSelectedRouteInfo();
    }

    function buildBookingText() {
      const customerName = (document.getElementById('customerName').value || '').trim();
      const phone = (document.getElementById('phone').value || '').trim();
      const serviceDate = document.getElementById('serviceDate').value;
      const pickupTime = document.getElementById('pickupTime').value;
      const pickup = (document.getElementById('pickup').value || '').trim();
      const dropoff = (document.getElementById('dropoff').value || '').trim();
      const passengers = (document.getElementById('passengers').value || '').trim();
      const notes = (document.getElementById('notes').value || '').trim();
      const pricingRow = getSelectedPricingRow();
      const car = carType.options[carType.selectedIndex].text;
      const status = bookingStatus.value;
      const deposit = Number(depositAmount.value || 0);
      const confirmer = (confirmPerson.value || '').trim() || 'Chưa nhập';
      const adminNoteValue = (adminNote.value || '').trim();
      const bookingCodeValue = bookingCode.value || createBookingCode();
      bookingCode.value = bookingCodeValue;
      const amount = pricingRow ? pricingRow.prices[carType.value] || 0 : 0;

      return [
        'THÔNG TIN ĐẶT XE DU LỊCH',
        `Mã đặt xe: ${bookingCodeValue}`,
        `Khách hàng: ${customerName || 'Chưa nhập'}`,
        `Số điện thoại: ${phone || 'Chưa nhập'}`,
        `Ngày sử dụng: ${serviceDate || 'Chưa chọn'}`,
        `Giờ đón: ${pickupTime || 'Chưa chọn'}`,
        `Tuyến đường / dịch vụ: ${pricingRow ? pricingRow.routeName : 'Chưa chọn'}`,
        `Lộ trình: ${pricingRow ? pricingRow.routePath : 'Chưa chọn'}`,
        `Hình thức chuyến: ${pricingRow ? pricingRow.tripType : 'Chưa chọn'}`,
        `Loại xe: ${car}`,
        `Số lượng khách: ${passengers || 'Chưa nhập'}`,
        `Điểm đón: ${pickup || 'Chưa nhập'}`,
        `Điểm trả: ${dropoff || 'Chưa nhập'}`,
        `Giá theo bảng: ${formatCurrency(amount)}`,
        `Trạng thái: ${status}`,
        deposit ? `Tiền cọc: ${formatCurrency(deposit)}` : 'Tiền cọc: Chưa có',
        `Admin phụ trách: ${confirmer}`,
        adminNoteValue ? `Ghi chú từ admin: ${adminNoteValue}` : 'Ghi chú từ admin: Chưa có',
        notes ? `Ghi chú khách hàng: ${notes}` : 'Ghi chú khách hàng: Không có',
        '',
        'Liên hệ: 0901.29.24.29',
        'Messenger: m.me/dulichgiaredananghoian1',
        'Email: dichvuxedulichphongthu@gmail.com',
        'Thanh toán qua VPBank: LE PHONG - 79791990',
        `Nội dung chuyển khoản tham khảo: ${transferContent.textContent}`
      ].join('\n');
    }

    function updateShareLinks(text, subject) {
      const encodedMsg = encodeURIComponent(text);
      whatsappBtn.href = `https://wa.me/84901292429?text=${encodedMsg}`;
      emailBtn.href = `mailto:dichvuxedulichphongthu@gmail.com?subject=${encodeURIComponent(subject)}&body=${encodedMsg}`;
    }

    function generateBookingInfo() {
      updateTransferContent();
      updateSelectedRouteInfo();
      const content = buildBookingText();
      summaryBox.textContent = content;
      updateShareLinks(content, 'Thông tin đặt xe du lịch');
    }

    function submitBookingRequest() {
      const deposit = Number(depositAmount.value || 0);
      if (deposit > 0 && deposit < 100000) {
        alert('Tiền cọc tối thiểu là 100.000 VNĐ.');
        return;
      }

      bookingStatus.value = 'Khách mới gửi yêu cầu';
      generateBookingInfo();

      const requestText = [
        `Mã đặt xe: ${bookingCode.value}`,
        'Trạng thái: Khách mới gửi yêu cầu',
        `Thời gian gửi yêu cầu: ${formatDateTimeNow()}`,
        'Đơn đang chờ admin kiểm tra và xác nhận.'
      ].join('\n');

      confirmBox.className = 'confirm-box pending';
      confirmBox.querySelector('.confirm-title').textContent = 'Đơn đang chờ admin xác nhận';
      confirmInfo.textContent = requestText;
      summaryBox.textContent = `${summaryBox.textContent}\n\nYÊU CẦU ĐẶT XE\n${requestText}`;
      updateShareLinks(summaryBox.textContent, 'Yêu cầu đặt xe du lịch');
    }

    function confirmBooking() {
      generateBookingInfo();

      if (!confirmCheck.checked) {
        alert('Vui lòng tích vào ô admin xác nhận thông tin đặt xe trước khi chốt đơn.');
        return;
      }

      const deposit = Number(depositAmount.value || 0);
      if (deposit > 0 && deposit < 100000) {
        alert('Tiền cọc tối thiểu là 100.000 VNĐ.');
        return;
      }

      const status = bookingStatus.value === 'Khách mới gửi yêu cầu' ? 'Admin đã xác nhận' : bookingStatus.value;
      bookingStatus.value = status;
      const confirmer = (confirmPerson.value || '').trim() || 'Admin Phong Thu';
      const adminNoteValue = (adminNote.value || '').trim();
      const confirmedAt = formatDateTimeNow();
      const code = bookingCode.value || createBookingCode();
      bookingCode.value = code;

      confirmBox.className = 'confirm-box';
      confirmBox.querySelector('.confirm-title').textContent =
        status === 'Đã cọc' ? 'Admin đã xác nhận và nhận cọc' : 'Admin đã xác nhận đặt xe';

      const confirmText = [
        `Mã đặt xe: ${code}`,
        `Trạng thái: ${status}`,
        `Thời gian admin xác nhận: ${confirmedAt}`,
        `Admin xác nhận: ${confirmer}`,
        deposit ? `Tiền cọc: ${formatCurrency(deposit)}` : 'Tiền cọc: Chưa có',
        adminNoteValue ? `Ghi chú từ admin: ${adminNoteValue}` : 'Ghi chú từ admin: Đơn đã được admin kiểm tra và xác nhận.',
        'Khách vui lòng giữ mã đặt xe để đối chiếu khi sử dụng dịch vụ.'
      ].join('\n');

      confirmInfo.textContent = confirmText;
      summaryBox.textContent = `${summaryBox.textContent}\n\nXÁC NHẬN TỪ ADMIN\n${confirmText}`;
      updateShareLinks(summaryBox.textContent, 'Admin xác nhận đặt xe du lịch');
    }

    function copySummary() {
      const text = summaryBox.textContent;
      if (!navigator.clipboard) {
        alert('Trình duyệt chưa hỗ trợ sao chép tự động.');
        return;
      }
      navigator.clipboard.writeText(text)
        .then(function () {
          alert('Đã sao chép nội dung đặt xe.');
        })
        .catch(function () {
          alert('Không thể sao chép tự động trên trình duyệt này.');
        });
    }

    function copyForExternalSend(callback) {
      const text = summaryBox.textContent;
      if (!text || text === 'Thông tin đặt xe sẽ hiển thị ở đây.') {
        generateBookingInfo();
      }
      const finalText = summaryBox.textContent;
      if (navigator.clipboard) {
        navigator.clipboard.writeText(finalText)
          .then(function () {
            callback();
            alert('Đã sao chép nội dung đặt xe. Vui lòng dán vào cuộc trò chuyện để gửi.');
          })
          .catch(function () {
            callback();
            alert('Không thể sao chép tự động. Vui lòng sao chép thủ công rồi gửi qua ứng dụng.');
          });
      } else {
        callback();
        alert('Trình duyệt chưa hỗ trợ sao chép tự động. Vui lòng sao chép thủ công rồi gửi qua ứng dụng.');
      }
    }

    function sendViaZalo() {
      copyForExternalSend(function () {
        window.open('https://zalo.me/0901292429', '_blank', 'noopener,noreferrer');
      });
    }

    function sendViaMessenger() {
      copyForExternalSend(function () {
        window.open('https://m.me/dulichgiaredananghoian1', '_blank', 'noopener,noreferrer');
      });
    }

    bookingCode.value = createBookingCode();
    populateRouteOptions();
    renderPricingTable();
    routeSelect.addEventListener('change', handleSelectionChange);
    tripTypeSelect.addEventListener('change', handleSelectionChange);
    carType.addEventListener('change', updateSelectedRouteInfo);
    document.getElementById('customerName').addEventListener('input', updateTransferContent);

    if (routeSelect.options.length > 0) {
      routeSelect.value = routeSelect.options[0].value;
      populateTripTypeOptions();
    }
    handleSelectionChange();
    generateBookingInfo();
  </script>
</body>
</html>
