THANH TUNG VINFAST – V22 MINH BACH TRA GOP + DO LUONG CHATBOT

Nen: V20-BO-SUNG-MINH-BACH-TRA-GOP (11/12/2026)
Bo sung: cac su kien do luong chatbot tu V21-DO-LUONG-CHATBOT (10/12/2026).

NOI DUNG
- Giu nguyen noi dung V20, bao gom phan minh bach vai tro tu van/kết noi ngan hang; khong truc tiep cap tin dung, phe duyet hoac giai ngan.
- Bo sung GA4 event chat_open khi mo chatbot.
- Bo sung GA4 event chat_start khi gui tin nhan dau tien.
- Bo sung GA4 event lead_submit khi gui yeu cau tu van thanh cong.
- Ap dung dong bo cho trang chu, trang bang gia, 6 trang dong xe va 25 trang chi tiet xe (33 trang HTML).
- Giu nguyen cac tep anh, script, bang gia, cong cu va backend trong V20.

KIEM TRA KY THUAT
- 33 trang HTML.
- 234 inline JavaScript blocks da kiem tra bang Node.js: khong co loi cu phap.
- 33/33 trang co du 3 su kien chatbot neu GA4 gtag duoc nap tren trang.
- ZIP integrity: passed.

TRIEN KHAI
- Giai nen ZIP va tai len Cloudflare Pages toan bo noi dung thu muc goc (khong chi index.html).
- Khong doi ten cac tep xe-01.html den xe-25.html, cac tep anh hoac thu muc assets.
- Sau deploy, mo website va Ctrl+Shift+R de bo cache.

CAN XAC NHAN SAU KHI DEPLOY
- Mo chatbot, gui cau hoi, gui yeu cau tu van thu va kiem tra GA4 Realtime/DebugView: chat_open, chat_start, lead_submit.
- Kiem tra Apps Script Web App, Google Sheets va email nhan lead; khong coi lead da gui thanh cong neu chua thay dong moi trong Sheet/email.
- API_URL dang duoc dien trong ma HTML. Van can xac nhan endpoint Apps Script /exec hien tai dang duoc deploy va co quyen truy cap phu hop; khong dua Gemini API key vao HTML.
- Thu tren desktop va dien thoai truoc khi chay quang cao.
