# PHÂN TÍCH TOÀN DIỆN ĐỒ ÁN: COURSES MANAGER

## 📋 GIỚI THIỆU CHUNG

**Đồ án**: Hệ thống quản lý lớp học trực tuyến (Courses Manager)  
**Công nghệ**: C# WinForms (Client), ASP.NET Core (Server), SQL Server (Database)  
**Kiến trúc**: 3 tầng (Client - Server - Database)

---

# ⚡ PHẦN 1: LUỒNG RESET MẬT KHẨU (EMAIL VERIFICATION)

## 📍 Sơ đồ Luồng Reset Mật Khẩu

```
┌─────────────────────────────────────────────────────────────────────┐
│                      LUỒNG RESET MẬT KHẨU                          │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────┐         ┌──────────────┐         ┌──────────────┐
│   CLIENT    │◄────────►│    SERVER    │◄────────►│  SQL SERVER  │
│             │          │              │          │              │
└─────────────┘          └──────────────┘          └──────────────┘
      △                        △                         △
      │                        │                         │
   BƯỚC 1:              BƯỚC 2:                    BƯỚC 3:
   Gửi Email        Tạo + Gửi OTP         Cập nhật mật khẩu
```

---

## 🔹 BƯỚC 1: CLIENT GỬI YÊU CẦU RESET (EmailVerification.cs)

### **UI Form - EmailVerification.Designer.cs**

```
┌─────────────────────────────────┐
│     FORM XÁC MINH EMAIL         │
├─────────────────────────────────┤
│ [Nhập email] [Gửi mã]          │  ← Bước 1
├─────────────────────────────────┤
│ [Mã OTP]                        │  ← Nhập OTP từ email
│ [Mật khẩu mới]                  │  ← Bước 2
│ [Xác nhận mật khẩu]             │
│ [Xác minh]                      │  ← Bước 2
└─────────────────────────────────┘
```

### **Code - EmailVerification.cs**

```csharp
// ============ BƯỚC 1: GỬI YÊU CẦU RESET ============
private async void gunabutguima_Click(object sender, EventArgs e)
{
    try
    {
        string email = gunatextmailxacminh.Text.Trim();
        if (string.IsNullOrWhiteSpace(email)) 
        { 
            MessageBox.Show("Nhập email"); 
            return; 
        }

        // 1️⃣ Tạo request yêu cầu reset
        var req = new 
        { 
            type = MsgType.RESET_REQUEST,  // type = "RESET_REQUEST"
            email = email                   // Email người dùng
        };
        
        // 2️⃣ Gửi JSON qua TCP tới Server
        await TcpHelper.SendLineAsync(
            JsonConvert.SerializeObject(req)
        );
        
        // 3️⃣ Thông báo cho user
        MessageBox.Show(
            "Yêu cầu đã gửi. Nếu email tồn tại, bạn sẽ nhận được OTP."
        );
    }
    catch (Exception ex)
    {
        MessageBox.Show("Lỗi gửi yêu cầu: " + ex.Message);
    }
}
```

**JSON được gửi đi:**
```json
{
    "type": "RESET_REQUEST",
    "email": "user@example.com"
}
```

---

## 🔹 BƯỚC 2: SERVER XỬ LÝ - TẠO & GỬI OTP (TcpServer.cs)

### **Code xử lý RESET_REQUEST trên Server**

```csharp
#region PASSWORD RESET - BƯỚC 1: NHẬN YÊU CẦU RESET
if (type == MsgType.RESET_REQUEST)
{
    ResetRequest rreq = null;
    try 
    { 
        rreq = JsonConvert.DeserializeObject<ResetRequest>(line); 
    }
    catch 
    { 
        await SendErr(wr, "RESET_REQUEST: dữ liệu không hợp lệ"); 
        continue; 
    }

    // ✅ Kiểm tra email có tồn tại không
    if (string.IsNullOrWhiteSpace(rreq.email) || 
        !Db.UsernameExists(rreq.email))
    {
        await SendErr(wr, "Không tìm thấy email.");
    }
    else
    {
        // 1️⃣ Tạo mã OTP 6 chữ số
        string otp = PasswordResetManager.GenerateOtpFor(
            rreq.email,  // Email người dùng
            5            // Thời hạn 5 phút
        );
        
        try
        {
            // 2️⃣ Gửi OTP qua email
            PasswordResetManager.SendOtpEmail(rreq.email, otp);
            
            // 3️⃣ Phản hồi thành công tới client
            await SendOk(
                wr, 
                MsgType.RESET_REQUEST, 
                "OTP đã được gửi tới email.", 
                null
            );
        }
        catch (Exception ex)
        {
            await SendErr(wr, "Không gửi được email: " + ex.Message);
        }
    }
    continue;
}
#endregion
```

---

## 🔹 BƯỚC 3: PasswordResetManager - QUẢN LÝ OTP

### **Code - PasswordResetManager.cs**

```csharp
// ============ LƯU TRỮ OTP ============
private static readonly ConcurrentDictionary<string, Entry> store = 
    new ConcurrentDictionary<string, Entry>(StringComparer.OrdinalIgnoreCase);

private class Entry
{
    public string Otp { get; set; }              // Mã OTP 6 chữ số
    public DateTime ExpiresAt { get; set; }      // Thời hạn (5 phút)
}

// ============ HÀM 1: TẠO OTP ============
public static string GenerateOtpFor(string email, int minutesValid = 5)
{
    // 1️⃣ Tạo mã ngẫu nhiên từ 100000 - 999999
    var otp = rnd.Next(100000, 999999).ToString();
    
    // 2️⃣ Lưu vào memory (ConcurrentDictionary)
    var entry = new Entry 
    { 
        Otp = otp,                                    // Mã: "123456"
        ExpiresAt = DateTime.UtcNow.AddMinutes(5)     // Hết hạn sau 5 phút
    };
    store[email] = entry;  // Key: email | Value: Entry
    
    return otp;
}

// ============ HÀM 2: GỬI EMAIL OTP ============
public static void SendOtpEmail(string toEmail, string otp)
{
    // 1️⃣ Lấy cấu hình SMTP từ App.config
    var host = ConfigurationManager.AppSettings["SmtpHost"];        // ví dụ: "smtp.gmail.com"
    var user = ConfigurationManager.AppSettings["SmtpUser"];        // Email gửi
    var pass = ConfigurationManager.AppSettings["SmtpPass"];        // Password ứng dụng
    var from = ConfigurationManager.AppSettings["SmtpFrom"] ?? user;
    int port = 587;  // TLS port
    
    // 2️⃣ Tạo email
    using (var mail = new MailMessage())
    {
        mail.From = new MailAddress(from);
        mail.To.Add(toEmail);
        mail.Subject = "Password reset - Mã xác minh";
        mail.Body = $"Mã xác minh của bạn là: {otp}\nMã có hiệu lực trong 5 phút.";
        
        // 3️⃣ Gửi qua SMTP
        using (var smtp = new SmtpClient(host, port))
        {
            smtp.Credentials = new NetworkCredential(user, pass);
            smtp.EnableSsl = true;
            smtp.Send(mail);
        }
    }
}

// ============ HÀM 3: XÁC MINH OTP ============
public static bool ValidateOtp(string email, string otp)
{
    // 1️⃣ Kiểm tra input
    if (string.IsNullOrWhiteSpace(email) || 
        string.IsNullOrWhiteSpace(otp)) 
        return false;
    
    // 2️⃣ Tìm entry trong store
    if (!store.TryGetValue(email, out var entry)) 
        return false;
    
    // 3️⃣ Kiểm tra thời hạn
    if (DateTime.UtcNow > entry.ExpiresAt)
    {
        store.TryRemove(email, out _);  // Xóa OTP hết hạn
        return false;
    }
    
    // 4️⃣ Kiểm tra mã OTP
    bool ok = string.Equals(entry.Otp, otp, StringComparison.Ordinal);
    
    // 5️⃣ Xóa OTP sau khi xác minh thành công
    if (ok) 
        store.TryRemove(email, out _);
    
    return ok;
}
```

**Cơ chế lưu trữ OTP:**
```
┌─────────────────────────────────────────────┐
│   ConcurrentDictionary<string, Entry>       │
├─────────────────────────────────────────────┤
│ Key: "user@example.com"                     │
│ Value: {                                    │
│   Otp: "123456"                             │
│   ExpiresAt: 2025-12-29 15:30:00 (UTC)     │
│ }                                           │
│                                             │
│ Sau 5 phút → Xóa khỏi Dictionary            │
│ Khi xác minh → Xóa ngay                     │
└─────────────────────────────────────────────┘
```

---

## 🔹 BƯỚC 4: CLIENT NHẬP OTP & MẬT KHẨU MỚI

### **Code - EmailVerification.cs (Bước 2)**

```csharp
// ============ BƯỚC 2: GỬI OTP + MẬT KHẨU MỚI ============
private async void gunabutxacminh_Click(object sender, EventArgs e)
{
    try
    {
        string email = gunatextmailxacminh.Text.Trim();
        string otp = gunatextotp.Text.Trim();
        string pass = gunatextmatkhaumoi.Text;
        string pass2 = gunatextxacnhanmatkhau.Text;

        // ✅ Kiểm tra mật khẩu khớp
        if (pass != pass2) 
        { 
            MessageBox.Show("Mật khẩu nhập lại không khớp."); 
            return; 
        }
        
        // ✅ Kiểm tra OTP không trống
        if (string.IsNullOrWhiteSpace(otp)) 
        { 
            MessageBox.Show("Nhập OTP."); 
            return; 
        }
        
        // ✅ Kiểm tra mật khẩu mạnh
        if (!Login_Signup.IsStrongPassword(pass)) 
        { 
            MessageBox.Show("Mật khẩu yếu."); 
            return; 
        }

        // 1️⃣ Tạo request xác nhận reset
        var req = new
        {
            type = MsgType.RESET_CONFIRM,           // "RESET_CONFIRM"
            email = email,                          // "user@example.com"
            otp = otp,                              // "123456"
            passwordHash = PasswordHasher.Sha256Hex(pass)  // SHA256 của mật khẩu
        };

        // 2️⃣ Gửi request tới server
        await TcpHelper.SendLineAsync(
            JsonConvert.SerializeObject(req)
        );
        
        MessageBox.Show(
            "Yêu cầu đổi mật khẩu đã gửi. Kiểm tra thông báo từ server."
        );
    }
    catch (Exception ex)
    {
        MessageBox.Show("Lỗi gửi yêu cầu: " + ex.Message);
    }
}
```

**JSON được gửi:**
```json
{
    "type": "RESET_CONFIRM",
    "email": "user@example.com",
    "otp": "123456",
    "passwordHash": "a665a45920422f9d417e4867efdc4fb8a04a1f3fff1fa07e998e86f7f7a27ae3"
}
```

---

## 🔹 BƯỚC 5: SERVER KIỂM MINH & CẬP NHẬT MẬT KHẨU

### **Code xử lý RESET_CONFIRM (TcpServer.cs)**

```csharp
#region PASSWORD RESET - BƯỚC 2: XÁC NHẬN RESET
if (type == MsgType.RESET_CONFIRM)
{
    ResetConfirmReq creq = null;
    try 
    { 
        creq = JsonConvert.DeserializeObject<ResetConfirmReq>(line); 
    }
    catch 
    { 
        await SendErr(wr, "RESET_CONFIRM: dữ liệu không hợp lệ"); 
        continue; 
    }

    // ✅ Kiểm tra dữ liệu đầu vào
    if (string.IsNullOrWhiteSpace(creq.email) || 
        string.IsNullOrWhiteSpace(creq.otp) || 
        string.IsNullOrWhiteSpace(creq.passwordHash))
    {
        await SendErr(wr, "Dữ liệu không hợp lệ.");
        continue;
    }

    // 1️⃣ KIỂM MINH OTP
    if (!PasswordResetManager.ValidateOtp(creq.email, creq.otp))
    {
        await SendErr(wr, "OTP không hợp lệ hoặc đã hết hạn.");
        continue;
    }

    try
    {
        // 2️⃣ CẬP NHẬT MẬT KHẨU TRONG DATABASE
        Db.UpdateUserPassword(creq.email, creq.passwordHash);
        
        // 3️⃣ GỬI PHẢN HỒI THÀNH CÔNG
        await SendOk(
            wr, 
            MsgType.RESET_CONFIRM, 
            "Mật khẩu đã được cập nhật.", 
            null
        );
    }
    catch (Exception ex)
    {
        await SendErr(wr, "Lỗi khi cập nhật mật khẩu: " + ex.Message);
    }
    continue;
}
#endregion
```

---

## 🔹 BƯỚC 6: CẬP NHẬT DATABASE (Db.cs)

### **Code - Db.cs**

```csharp
public static void UpdateUserPassword(string email, string passwordHex)
{
    using (var cn = new SqlConnection(ConnStr))
    using (var cmd = new SqlCommand(
        @"UPDATE dbo.Users 
          SET PasswordEncrypted = @ph 
          WHERE Email = @em", 
        cn))
    {
        cmd.Parameters.AddWithValue("@ph", passwordHex);
        cmd.Parameters.AddWithValue("@em", email);
        
        cn.Open();
        cmd.ExecuteNonQuery();  // Thực thi UPDATE
    }
}
```

**SQL thực thi:**
```sql
UPDATE dbo.Users 
SET PasswordEncrypted = 'a665a45920422f9d417e4867efdc4fb8a04a1f3fff1fa07e998e86f7f7a27ae3'
WHERE Email = 'user@example.com'
```

---

## 📊 TÓMA TẮT LUỒNG RESET MẬT KHẨU

| Bước | Hành động | File | Hàm |
|------|-----------|------|-----|
| 1 | Client gửi email | EmailVerification.cs | gunabutguima_Click |
| 2 | Server kiểm tra email | TcpServer.cs | RESET_REQUEST handler |
| 3 | Tạo OTP & gửi email | PasswordResetManager.cs | GenerateOtpFor, SendOtpEmail |
| 4 | Client nhập OTP + mật khẩu | EmailVerification.cs | gunabutxacminh_Click |
| 5 | Server xác minh OTP | TcpServer.cs | RESET_CONFIRM handler |
| 6 | Cập nhật DB | Db.cs | UpdateUserPassword |

---

# ⚡ PHẦN 2: LUỒNG HIỆN THÀNH VIÊN NHÓM (GROUP MEMBERS)

## 📍 Sơ đồ Luồng Hiện Danh Sách Thành Viên

```
┌────────────────────────────────────────────────────────┐
│             LUỒNG HIỆN DANH SÁCH THÀNH VIÊN            │
└────────────────────────────────────────────────────────┘

USER clicks "Xem thành viên"
        │
        ▼
  MembersForm (UI)
        │
        ├──────────────────────┬─────────────────────┐
        ▼                      ▼                     ▼
  Constructor 1         Constructor 2           LoadMembersAsync
  (roomCode string)   (IEnumerable<Members>)   (gọi Helper)
        │                      │                     │
        │              (Truyền danh sách sẵn)        │
        │                      │                     │
        └──────────────────────┼─────────────────────┘
                              ▼
                   GroupMembersHelper.ShowMembersDialogAsync()
                              │
                              ├─────────────────────┐
                              ▼                     ▼
                   RequestMembersAsync         ShowUI Dialog
                              │
                    (Gửi GET_GROUP_MEMBERS)
                              │
                    ┌─────────▼──────────┐
                    │     TcpServer      │
                    │   (Server-side)    │
                    └─────────┬──────────┘
                              │
                    ┌─────────▼──────────────┐
                    │   Db.GetGroupMembers   │
                    │   (SQL Query)          │
                    └─────────┬──────────────┘
                              │
                    ┌─────────▼──────────────┐
                    │    SQL Server          │
                    │ ClassMembers + Users   │
                    └─────────┬──────────────┘
                              │
                    (GROUP_MEMBERS Response)
                              │
                    ┌─────────▼──────────────┐
                    │  MembersForm.PopulateList│
                    │  (Hiển thị ListView)   │
                    └────────────────────────┘
```

---

## 🔹 BƯỚC 1: NGƯỜI DÙNG MỞ FORM DANH SÁCH THÀNH VIÊN

### **Có 2 cách khởi tạo MembersForm:**

```csharp
// ============ CÁCH 1: Khi chưa có danh sách (server sẽ lấy) ============
var membersForm = new MembersForm(roomCode: "class001");
membersForm.ShowDialog();

// ============ CÁCH 2: Khi đã có danh sách (không cần gọi server) ============
var members = new List<MemberDto> 
{ 
    new MemberDto { email = "a@gmail.com", fullName = "Nguyễn Văn A", role = "Teacher" }
};
var membersForm = new MembersForm(members, roomCode: "class001");
membersForm.ShowDialog();
```

---

## 🔹 BƯỚC 2: KHỞI TẠO FORM & TẠO UI (MembersForm.cs)

### **Code - Constructor 1: Chỉ có roomCode**

```csharp
public MembersForm(string roomCode)
{
    InitializeComponent();
    
    // 1️⃣ Cấu hình UI
    Text = string.IsNullOrEmpty(roomCode) 
        ? "Group Members" 
        : $"Members of {roomCode}";  // Tiêu đề: "Members of class001"
    
    StartPosition = FormStartPosition.CenterParent;
    FormBorderStyle = FormBorderStyle.None;
    
    // 2️⃣ Cấu hình ListView (hiển thị danh sách)
    ConfigureListView();
    
    // 3️⃣ Cấu hình button Đóng
    btnClose.Text = "Close";
    btnClose.Click += (s, e) => Close();
    
    // 4️⃣ Tải danh sách từ server
    LoadMembersAsync(roomCode);
}

// ============ HÀM TẠO LISTVIEW ============
private void ConfigureListView()
{
    lvMember.View = View.Details;           // Hiển thị chi tiết (bảng)
    lvMember.FullRowSelect = true;          // Chọn toàn bộ dòng
    lvMember.GridLines = true;              // Hiện lưới
    lvMember.MultiSelect = false;           // Chỉ chọn 1 dòng
    
    // Tạo cột
    lvMember.Columns.Add("Email", 300);          // Cột Email (rộng 300px)
    lvMember.Columns.Add("Full name", 260);      // Cột Tên (rộng 260px)
    lvMember.Columns.Add("Role", 100);           // Cột Vai trò (rộng 100px)
}

// ============ HÀM TẢI DANH SÁCH BẤT ĐỒNG BỘ ============
private async void LoadMembersAsync(string roomCode)
{
    if (string.IsNullOrWhiteSpace(roomCode))
        return;

    try
    {
        // 🔄 Gọi helper để request danh sách từ server
        var members = await GroupMembersHelper.RequestMembersAsync(roomCode);
        
        // 📊 Hiển thị danh sách
        PopulateList(members ?? Enumerable.Empty<MemberDto>());
    }
    catch (Exception ex)
    {
        if (!IsDisposed)
            MessageBox.Show(
                this, 
                "Không thể tải danh sách thành viên: " + ex.Message, 
                "Lỗi", 
                MessageBoxButtons.OK, 
                MessageBoxIcon.Error
            );
    }
}
```

### **Code - Constructor 2: Có sẵn danh sách**

```csharp
public MembersForm(IEnumerable<MemberDto> members, string roomCode = null) 
    : this(roomCode ?? "")
{
    // Nếu đã truyền members trực tiếp, bỏ qua request server
    if (members != null && members.Any())
    {
        PopulateList(members);
    }
}
```

---

## 🔹 BƯỚC 3: GỬI YÊU CẦU LẤY DANH SÁCH (GroupMembersHelper.cs)

### **Code - RequestMembersAsync (Core Logic)**

```csharp
public static async Task<IEnumerable<MemberDto>> RequestMembersAsync(
    string roomCode, 
    int timeoutMs = 10000)
{
    if (string.IsNullOrWhiteSpace(roomCode)) 
        throw new ArgumentException(nameof(roomCode));

    // 1️⃣ TẠO TASKCOMPLETIONSOURCE (Để chờ response)
    var tcs = new TaskCompletionSource<IEnumerable<MemberDto>>(
        TaskCreationOptions.RunContinuationsAsynchronously
    );
    var cts = new CancellationTokenSource();

    // 2️⃣ TẠO REQUEST ID UNIQUE (GUID)
    string requestId = Guid.NewGuid().ToString("N");
    // Ví dụ: "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6"

    // 3️⃣ TẠO HANDLER ĐỂ NHẬN RESPONSE
    Action<string> handler = null;
    handler = (line) =>
    {
        try
        {
            Debug.WriteLine("[DEBUG] Incoming: " + line);
            
            // Đọc loại message
            var probe = JsonConvert.DeserializeObject<dynamic>(line);
            string t = (string)probe?.type ?? "";
            
            // Kiểm tra xem có phải GROUP_MEMBERS không
            if (!string.Equals(t, "GROUP_MEMBERS", StringComparison.OrdinalIgnoreCase))
                return;

            // Kiểm tra requestId khớp không (trường hợp nhiều request)
            string respId = (string)probe.requestId;
            if (!string.IsNullOrEmpty(respId) && 
                !string.Equals(respId, requestId, StringComparison.OrdinalIgnoreCase))
                return;

            // ✅ Phân tích JSON response
            var res = JsonConvert.DeserializeObject<GroupMembersRes>(line);
            
            // Ngừng listening
            TcpHelper.OnMessageReceived -= handler;
            cts.Cancel();
            
            // ✅ Hoàn thành Task với danh sách members
            tcs.TrySetResult(res?.members ?? new MemberDto[0]);
        }
        catch (Exception ex)
        {
            TcpHelper.OnMessageReceived -= handler;
            cts.Cancel();
            tcs.TrySetException(ex);
        }
    };

    // 4️⃣ SUBSCRIBE VÀO EVENT NHẬN MESSAGE
    TcpHelper.OnMessageReceived += handler;

    // 5️⃣ TẠO REQUEST
    var req = new GetGroupMembersReq 
    { 
        roomCode = roomCode,      // "class001"
        requestId = requestId     // GUID để match response
    };
    
    string jsonReq = JsonConvert.SerializeObject(req);
    Debug.WriteLine("[DEBUG] Sending request: " + jsonReq);

    // 6️⃣ GỬI REQUEST TỚI SERVER
    await TcpHelper.SendLineAsync(jsonReq);

    // 7️⃣ CHỜ RESPONSE VỚI TIMEOUT (10 giây)
    var delayTask = Task.Delay(timeoutMs, cts.Token)
        .ContinueWith(_ => { }, TaskScheduler.Default);
    
    var completed = await Task.WhenAny(tcs.Task, delayTask);

    // 8️⃣ KIỂM TRA TIMEOUT
    if (completed != tcs.Task)
    {
        try { TcpHelper.OnMessageReceived -= handler; } catch { }
        throw new TimeoutException(
            "Timeout waiting for GROUP_MEMBERS response."
        );
    }

    return await tcs.Task;
}
```

**JSON Request gửi đi:**
```json
{
    "type": "GET_GROUP_MEMBERS",
    "roomCode": "class001",
    "requestId": "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6"
}
```

---

## 🔹 BƯỚC 4: SERVER XỬ LÝ (TcpServer.cs)

### **Code xử lý GET_GROUP_MEMBERS**

```csharp
#region GET_GROUP_MEMBERS (MỚI)

if (type == MsgType.GET_GROUP_MEMBERS)
{
    GetGroupMembersReq greq = null;
    try
    {
        greq = JsonConvert.DeserializeObject<GetGroupMembersReq>(line);
    }
    catch
    {
        await SendErr(wr, "GET_GROUP_MEMBERS: dữ liệu không hợp lệ");
        Log(ep, "send: ERROR get_group_members json");
        continue;
    }

    // ✅ Kiểm tra đăng nhập
    if (myInfo == null)
    {
        await SendErr(wr, "Bạn cần đăng nhập trước");
        Log(ep, "send: ERROR not logged in");
        continue;
    }

    // ✅ Kiểm tra roomCode
    if (string.IsNullOrWhiteSpace(greq.roomCode))
    {
        await SendErr(wr, "roomCode không được để trống");
        Log(ep, "send: ERROR empty roomCode");
        continue;
    }

    // 1️⃣ LẤY DANH SÁCH THÀNH VIÊN TỪ DATABASE
    var members = Db.GetGroupMembers(greq.roomCode);

    // 2️⃣ TẠO RESPONSE
    var mres = new GroupMembersRes
    {
        type = MsgType.GROUP_MEMBERS,    // "GROUP_MEMBERS"
        roomCode = greq.roomCode,         // "class001"
        members = members,                // Danh sách members
        requestId = greq.requestId        // Trả về requestId để client match
    };

    // 3️⃣ GỬI RESPONSE
    string outJson = JsonConvert.SerializeObject(mres);
    await wr.WriteLineAsync(outJson);
    await wr.FlushAsync();

    Log(ep, $"send: GROUP_MEMBERS for room {greq.roomCode} with {members?.Count ?? 0} members");
    continue;
}

#endregion
```

---

## 🔹 BƯỚC 5: DATABASE QUERY (Db.cs)

### **Code - GetGroupMembers**

```csharp
public static List<GroupMemberDto> GetGroupMembers(string roomCode)
{
    var list = new List<GroupMemberDto>();

    using (var cn = new SqlConnection(ConnStr))
    using (var cmd = new SqlCommand(
        @"SELECT DISTINCT cm.Email, 
                  ISNULL(u.Firstname + ' ' + u.Surname, cm.Email) AS FullName, 
                  cm.Role
           FROM dbo.ClassMembers cm
           INNER JOIN dbo.Classes c ON cm.ClassId = c.Id
           LEFT JOIN dbo.Users u ON cm.Email = u.Email
           WHERE c.Code = @roomCode
           ORDER BY cm.Role DESC, cm.Email", 
        cn))
    {
        cmd.Parameters.AddWithValue("@roomCode", roomCode);
        cn.Open();
        
        using (var rd = cmd.ExecuteReader())
        {
            while (rd.Read())
            {
                list.Add(new GroupMemberDto
                {
                    email = rd.IsDBNull(0) ? null : rd.GetString(0),
                    fullName = rd.IsDBNull(1) ? null : rd.GetString(1),
                    role = rd.IsDBNull(2) ? null : rd.GetString(2)
                });
            }
        }
    }

    return list;
}
```

**SQL chi tiết:**
```sql
SELECT DISTINCT cm.Email, 
                ISNULL(u.Firstname + ' ' + u.Surname, cm.Email) AS FullName, 
                cm.Role
FROM dbo.ClassMembers cm
INNER JOIN dbo.Classes c ON cm.ClassId = c.Id      -- Lớp mà thành viên thuộc
LEFT JOIN dbo.Users u ON cm.Email = u.Email        -- Thông tin người dùng
WHERE c.Code = 'class001'                           -- Lọc theo class code
ORDER BY cm.Role DESC, cm.Email                     -- Sắp xếp: Role trước, sau đó Email
```

**Kết quả SQL (Ví dụ):**
```
| Email          | FullName          | Role    |
|----------------|-------------------|---------|
| teacher@x.com  | Nguyễn Văn A      | Teacher |
| student1@x.com | Trần Thị B        | Student |
| student2@x.com | Lê Văn C          | Student |
```

---

## 🔹 BƯỚC 6: HIỂN THỊ DANH SÁCH (MembersForm.cs)

### **Code - PopulateList**

```csharp
private void PopulateList(IEnumerable<MemberDto> members)
{
    // ✅ Kiểm tra nếu không phải UI thread → BeginInvoke
    if (InvokeRequired)
    {
        BeginInvoke(new Action<IEnumerable<MemberDto>>(PopulateList), members);
        return;
    }

    // 1️⃣ TẠM DỪNG LISTVIEW (để không flickering)
    lvMember.BeginUpdate();
    try
    {
        // 2️⃣ XÓA DỮ LIỆU CŨ
        lvMember.Items.Clear();
        
        // 3️⃣ THÊM DỮ LIỆU MỚI
        foreach (var m in members)
        {
            // Tạo dòng (item) đầu tiên có Email
            var it = new ListViewItem(m.email ?? "");
            
            // Thêm các cột tiếp theo (SubItems)
            it.SubItems.Add(m.fullName ?? "");
            it.SubItems.Add(m.role ?? "");
            
            // Thêm dòng vào ListView
            lvMember.Items.Add(it);
        }
    }
    finally
    {
        // 4️⃣ TIẾP TỤC VẼ LISTVIEW
        lvMember.EndUpdate();
    }
}
```

**Kết quả UI:**
```
┌─────────────────────────────────────────────┐
│          Members of class001                │
├─────────────────┬──────────────┬────────────┤
│ Email           │ Full name    │ Role       │
├─────────────────┼──────────────┼────────────┤
│ teacher@x.com   │ Nguyễn Văn A │ Teacher    │
│ student1@x.com  │ Trần Thị B   │ Student    │
│ student2@x.com  │ Lê Văn C     │ Student    │
└─────────────────┴──────────────┴────────────┘
        [Đóng]
```

---

## 🔹 BƯỚC 7 (Optional): HIỂN THỊ DIALOG (GroupMembersHelper.cs)

### **Code - ShowMembersDialogAsync**

```csharp
public static async Task ShowMembersDialogAsync(
    string roomCode, 
    IWin32Window owner = null)
{
    IEnumerable<MemberDto> members;
    
    try
    {
        // 1️⃣ LẤY DANH SÁCH THÀNH VIÊN
        members = await RequestMembersAsync(roomCode);
    }
    catch (Exception ex)
    {
        // ❌ Lỗi → Hiện MessageBox
        MessageBox.Show(
            owner ?? Application.OpenForms[0], 
            "Lỗi khi lấy members: " + ex.Message, 
            "Error", 
            MessageBoxButtons.OK, 
            MessageBoxIcon.Error
        );
        return;
    }

    // 2️⃣ HIỆN DIALOG
    Control uiOwner = owner as Control ?? 
        (Application.OpenForms.Count > 0 ? Application.OpenForms[0] : null);
    
    if (uiOwner != null && !uiOwner.IsDisposed)
    {
        uiOwner.BeginInvoke(new Action(() =>
        {
            using (var f = new MembersForm(members, roomCode))
                f.ShowDialog(uiOwner);
        }));
    }
    else
    {
        using (var f = new MembersForm(members, roomCode))
            f.ShowDialog();
    }
}
```

---

## 📊 TÓMA TẮT LUỒNG HIỆN THÀNH VIÊN NHÓM

| Bước | Hành động | File | Hàm |
|------|-----------|------|-----|
| 1 | Mở form danh sách | MembersForm.cs | Constructor |
| 2 | Gửi request | GroupMembersHelper.cs | RequestMembersAsync |
| 3 | Server nhận request | TcpServer.cs | GET_GROUP_MEMBERS handler |
| 4 | Query database | Db.cs | GetGroupMembers |
| 5 | Trả response | TcpServer.cs | Gửi GROUP_MEMBERS |
| 6 | Hiển thị danh sách | MembersForm.cs | PopulateList |

---

# ⚡ PHẦN 3: LUỒNG THIẾT LẬP QUYỀN HẠN (SETTING ROLE)

## 📍 Sơ đồ Luồng Thiết Lập Quyền Hạn

```
┌─────────────────────────────────────────────────────┐
│         LUỒNG THIẾT LẬP QUYỀN HẠN USER             │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│     SettingRole Form                        │
│  (Chỉ Admin/Teacher được dùng)              │
├─────────────────────────────────────────────┤
│ ┌────────────────────────────────────────┐  │
│ │ [Tìm kiếm email...]                    │  │ ← Tìm kiếm
│ ├────────────────────────────────────────┤  │
│ │ DataGridView (Danh sách user)          │  │ ← Load bằng DbClient.GetAllUsers()
│ │ ┌─────────────────────────────────────┐│  │
│ │ │ Email          │ Role               ││  │
│ │ ├────────────────────────────────────┤│  │
│ │ │ user1@x.com    │ Student            ││  │ ← Click để chọn
│ │ │ user2@x.com    │ Teacher            ││  │
│ │ │ user3@x.com    │ Student            ││  │
│ │ └─────────────────────────────────────┘│  │
│ ├────────────────────────────────────────┤  │
│ │ Email: [user1@x.com]       (Read-only) │  │
│ │ Role:  [Student    ▼]  (Select box)    │  │ ← Click để chọn Role mới
│ │           Student                      │  │
│ │           Teacher                      │  │
│ ├────────────────────────────────────────┤  │
│ │                  [Xác nhận]             │  │ ← Lưu vào Database
│ └────────────────────────────────────────┘  │
│                                             │
│ ✅ Cập nhật thành công                     │
└─────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────┐
│     DbClient (Client-side)        │
├──────────────────────────────────┤
│ UpdateUserRole(email, role)      │
│  → SQL Server                    │
└──────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────┐
│        SQL Server                │
├──────────────────────────────────┤
│ UPDATE Users SET Role = ?        │
│ UPDATE ClassMembers SET Role = ? │
│ (Transaction)                    │
└──────────────────────────────────┘
```

---

## 🔹 BƯỚC 1: MỞ FORM VÀ TẢI DANH SÁCH USER

### **UI Form - SettingRole.Designer.cs**

```
┌──────────────────────────────────────────┐
│       THIẾT LẬP QUYỀN HẠN USER           │
├──────────────────────────────────────────┤
│ Tìm kiếm: [___________________]          │
├──────────────────────────────────────────┤
│ ┌─────────────────────────────────────┐  │
│ │ Email            │ Role             │  │
│ ├──────────────────────────────────────┤  │
│ │ user1@gmail.com  │ Student          │  │ ← Click để chọn
│ │ user2@gmail.com  │ Teacher          │  │
│ │ ...              │ ...              │  │
│ └─────────────────────────────────────┘  │
├──────────────────────────────────────────┤
│ Email: [user1@gmail.com]  (Textbox)      │
│ Role:  [Student          ▼]  (Combobox) │
│        Student, Teacher                 │
├──────────────────────────────────────────┤
│                            [Xác nhận]    │
└──────────────────────────────────────────┘
```

---

## 🔹 BƯỚC 2: KHỞI TẠO FORM & TẢI DỮ LIỆU (SettingRole.cs)

### **Code - Constructor**

```csharp
public SettingRole()
{
    InitializeComponent();
    
    // 1️⃣ TẢI DANH SÁCH USER TỪ DATABASE
    LoadUserList();

    // 2️⃣ THÊM ITEMS VÀO COMBOBOX (ROLE)
    comborole.Items.Add("Student");   // Vai trò Student
    comborole.Items.Add("Teacher");   // Vai trò Teacher

    // 3️⃣ GÁN SỰ KIỆN
    maildata.CellClick += maildata_CellClick;      // Click dòng → hiện email + role
    butsave.Click += butsave_Click;                // Click nút Xác nhận → cập nhật
}

// ============ HÀM 1: TẢI DANH SÁCH USER ============
private void LoadUserList()
{
    // Gọi DbClient để lấy tất cả user từ database
    maildata.DataSource = DbClient.GetAllUsers();
    // → Hiển thị lên DataGridView
}
```

---

## 🔹 BƯỚC 3: CHỌN USER TỪ DATAGRIDVIEW

### **Code - Xử lý Click Cell**

```csharp
private void maildata_CellClick(object sender, DataGridViewCellEventArgs e)
{
    // ✅ Kiểm tra hàng có hợp lệ không
    if (e.RowIndex >= 0)
    {
        // 1️⃣ LẤY DỮ LIỆU DỰA TRÊN HÀNG ĐƯỢC CLICK
        DataGridViewRow row = maildata.Rows[e.RowIndex];

        // 2️⃣ HỊ THỊEMAIL VÀO TEXTBOX
        mailrole.Text = row.Cells["Email"].Value.ToString();
        // Ví dụ: "user1@gmail.com"

        // 3️⃣ HỊ THỊROLE VÀO COMBOBOX
        comborole.SelectedItem = row.Cells["Role"].Value.ToString();
        // Ví dụ: "Student"
    }
}
```

**Ví dụ:**
```
User click dòng 2:
  Email: user2@gmail.com
  Role:  Teacher

Kết quả:
  mailrole.Text = "user2@gmail.com"
  comborole.SelectedItem = "Teacher"
```

---

## 🔹 BƯỚC 4: CHỌN ROLE MỚI TỪ COMBOBOX

```csharp
// Người dùng click vào Combobox và chọn Role mới
// Ví dụ: Từ "Student" → "Teacher"

// Combobox sẽ update: comborole.SelectedItem = "Teacher"
```

---

## 🔹 BƯỚC 5: NHẤN NÚT XÁC NHẬN - CẬP NHẬT DATABASE

### **Code - Xử lý Nút Save**

```csharp
private void butsave_Click(object sender, EventArgs e)
{
    // 1️⃣ LẤY DỮ LIỆU TỪ FORM
    string email = mailrole.Text.Trim();
    string role = comborole.SelectedItem?.ToString();

    // 2️⃣ KIỂM TRA INPUT
    if (string.IsNullOrEmpty(email))
    {
        MessageBox.Show("Vui lòng chọn user trong bảng!");
        return;
    }

    if (string.IsNullOrEmpty(role))
    {
        MessageBox.Show("Vui lòng chọn Role!");
        return;
    }

    // 3️⃣ CẬP NHẬT DATABASE
    DbClient.UpdateUserRole(email, role);
    // Ví dụ: email="user1@gmail.com", role="Teacher"

    // 4️⃣ THÔNG BÁO THÀNH CÔNG
    MessageBox.Show(
        "Cập nhật quyền thành công!", 
        "Success",
        MessageBoxButtons.OK, 
        MessageBoxIcon.Information
    );

    // 5️⃣ TẢI LẠI DANH SÁCH (refresh)
    LoadUserList();
}
```

---

## 🔹 BƯỚC 6: KIẾM TỪ KHÓA (OPTIONAL)

### **Code - Tìm Kiếm Theo Email**

```csharp
private void searchbox_TextChanged(object sender, EventArgs e)
{
    // 1️⃣ LẤY KỮ KHÓA TỪ TEXTBOX TÌM KIẾM
    string keyword = searchbox.Text.Trim().ToLower();

    // 2️⃣ LẤY TOÀN BỘ DANH SÁCH USER
    DataTable dt = DbClient.GetAllUsers();

    // 3️⃣ LỌC DANH SÁCH (LINQ)
    var filtered = dt.AsEnumerable()
                     .Where(row => row.Field<string>("Email")
                                      .ToLower()
                                      .Contains(keyword));

    // 4️⃣ CẬP NHẬT DATAGRIDVIEW
    if (filtered.Any())
        maildata.DataSource = filtered.CopyToDataTable();
    else
        maildata.DataSource = null;  // Không tìm thấy
}
```

**Ví dụ tìm kiếm:**
```
Keyword: "gmail"

Kết quả hiển thị:
  user1@gmail.com    Student
  user2@gmail.com    Teacher
  (user3@yahoo.com không hiển thị)
```

---

## 🔹 BƯỚC 7: CẬP NHẬT DATABASE (DbClient.cs)

### **Code - UpdateUserRole**

```csharp
public static void UpdateUserRole(string email, string role)
{
    using (var cn = new SqlConnection(ConnStr))
    {
        cn.Open();
        
        // 1️⃣ TẠO TRANSACTION (để đảm bảo cập nhật nguyên tử)
        using (var tx = cn.BeginTransaction())
        {
            // 2️⃣ CẬP NHẬT BẢNG Users
            using (var cmd = new SqlCommand(
                @"UPDATE dbo.Users 
                  SET Role = @role 
                  WHERE Email = @email", 
                cn, tx))
            {
                cmd.Parameters.AddWithValue("@role", role);      // "Teacher"
                cmd.Parameters.AddWithValue("@email", email);    // "user1@gmail.com"
                cmd.ExecuteNonQuery();
            }

            // 3️⃣ CẬP NHẬT BẢNG ClassMembers (để đồng bộ)
            using (var cmd = new SqlCommand(
                @"UPDATE dbo.ClassMembers 
                  SET Role = @role 
                  WHERE Email = @email", 
                cn, tx))
            {
                cmd.Parameters.AddWithValue("@role", role);
                cmd.Parameters.AddWithValue("@email", email);
                cmd.ExecuteNonQuery();
            }

            // 4️⃣ COMMIT TRANSACTION (hoàn tất)
            tx.Commit();
        }
    }
}
```

**SQL thực thi:**
```sql
-- Transaction bắt đầu
BEGIN TRANSACTION

-- Cập nhật bảng Users
UPDATE dbo.Users 
SET Role = 'Teacher' 
WHERE Email = 'user1@gmail.com'

-- Cập nhật bảng ClassMembers (đảm bảo đồng bộ)
UPDATE dbo.ClassMembers 
SET Role = 'Teacher' 
WHERE Email = 'user1@gmail.com'

-- Commit transaction (nếu cả hai thành công)
COMMIT TRANSACTION
```

---

## 🔹 BƯỚC 8: REFRESH DANH SÁCH

```csharp
// Sau khi cập nhật thành công, reload danh sách từ database
LoadUserList();

// Kết quả:
// Email             Role
// user1@gmail.com   Teacher  ← (Đã cập nhật từ Student → Teacher)
// user2@gmail.com   Teacher
// user3@gmail.com   Student
```

---

## 📊 TÓMA TẮT LUỒNG THIẾT LẬP QUYỀN HẠN

| Bước | Hành động | File | Hàm |
|------|-----------|------|-----|
| 1 | Mở form & tải danh sách | SettingRole.cs | Constructor, LoadUserList |
| 2 | Click dòng → chọn user | SettingRole.cs | maildata_CellClick |
| 3 | Chọn role từ Combobox | SettingRole.Designer.cs | comborole |
| 4 | Nhấn nút Xác nhận | SettingRole.cs | butsave_Click |
| 5 | Cập nhật database | DbClient.cs | UpdateUserRole |
| 6 | Refresh danh sách | SettingRole.cs | LoadUserList |

---

# 📊 SO SÁNH 3 LUỒNG

## Bảng So Sánh

| Tiêu Chí | Reset Mật Khẩu | Hiện Thành Viên | Thiết Lập Quyền |
|----------|---|---|---|
| **Mục đích** | Cho phép user đặt lại mật khẩu quên | Hiển thị danh sách thành viên lớp | Cập nhật vai trò user |
| **Bắt đầu từ** | Form login (quên mật khẩu) | Nút "Xem thành viên" trong lớp | Admin panel (SettingRole) |
| **Kỹ thuật chủ yếu** | OTP + Email + Password hashing | Async/Await + TaskCompletionSource | LINQ + Transaction SQL |
| **Database** | UPDATE Users (password) | SELECT from ClassMembers + Users | UPDATE 2 bảng (Users + ClassMembers) |
| **User cần thiết** | Bất kỳ ai | Bất kỳ ai trong lớp | Admin/Teacher (quyền cấp cao) |
| **Công nghệ đặc biệt** | SMTP email, PasswordResetManager | GroupMembersHelper, WaitAny | DataGridView, DataTable |

---

# 🔐 LUỒNG BẢOMẬT TRONG RESET MẬT KHẨU

```
Step 1: Client gửi email (không cần mật khẩu cũ)
        └─ An toàn ✅ (bất kỳ ai cũng có thể yêu cầu, nhưng OTP sẽ gửi qua email)

Step 2: Server tạo OTP & lưu vào memory
        └ Hạn chế ⚠️ (OTP chỉ tồn tại 5 phút, không lưu DB)

Step 3: Gửi OTP qua email
        └ Bảo mật ✅ (Chỉ người có quyền truy cập email mới nhận được)

Step 4: Client gửi OTP + mật khẩu mới (dạng Hash SHA256)
        └ Bảo mật ✅ (Mật khẩu đã hash, không gửi plain text)

Step 5: Server xác minh OTP, cập nhật mật khẩu trong DB
        └ Bảo mật ✅ (OTP được xóa sau xác minh, không thể tái sử dụng)
```

---

# 🎯 KẾT LUẬN

## 3 Luồng Chính Đều Sử Dụng:

1. **Mô hình Client-Server** - Tách riêng logic business và database
2. **Serialization JSON** - Dễ dàng truyền tải dữ liệu qua network
3. **Async/Await** - Không làm giật UI khi chờ response từ server
4. **Parameterized SQL** - Chống SQL injection
5. **Error Handling** - Xử lý lỗi toàn diện từ client đến server

Các luồng này kết hợp lại tạo thành một hệ thống quản lý lớp học hoàn chỉnh, an toàn và hiệu quả! 🚀
