THANH TUNG VINFAST – WEBSITE + CHATBOT + CONG CU TRA GOP V2
Nen website: HOAN THIEN TRACKING 07/12/2026 V3
Cong cu tra gop: tach rieng tu ban TRA GOP DE HIEU 09/12/2026
Chatbot: bo widget V1, chua cau hinh endpoint Apps Script tren website.

NOI DUNG
- Giu bo website V3 lam nen: 33 trang, QR Zalo ca nhan, cac tep tracking va cac su kien GA4.
- Chi thay khu vuc ho tro tai chinh/cong cu tra gop tren trang chu bang phien ban de doc hon.
- Cong cu moi: nhap so tien vay theo VNĐ co dinh dang hang nghin; hien thi cach doc theo trieu dong.
- Chon thoi han theo thang/nam; chon du no giam dan hoac du no co dinh.
- Ket qua tach tien goc thang dau, tien lai thang dau, tong lai va lich tra no tung thang.
- Them chatbot tren cac trang HTML; co hoi dap mau, cau hoi nhanh va bieu mau nhan yeu cau tu van.
- Backend Apps Script tao Google Sheet va gui email den thanhphuong09218@gmail.com; AI Gemini chi hoat dong sau khi cau hinh API key.

QUAN TRONG
- Khong su dung nguyen goi TRA-GOP-DE-HIEU-09-12-2026.zip lam bo website.
- Khong tu dong deploy len Cloudflare. Hay kiem tra ZIP va hoan tat cau hinh backend truoc.
- Chatbot hien chua ket noi backend vi API_URL dang de trong. Khi chua cau hinh, no chi tra loi theo mau va KHONG gui lead di.
- Chua co khoa Gemini API, URL Apps Script /exec, quyen Google Sheets/Mail va chua test lead that. Khong coi chatbot da san sang chay quang cao.

CAU HINH CHATBOT
1. Dang nhap Google bang thanhphuong09218@gmail.com.
2. Mo https://script.google.com/ va tao project moi.
3. Dan noi dung CHATBOT-BACKEND/Code.gs vao tep Code.gs.
4. Trong Project Settings > Script Properties, them GEMINI_API_KEY = khoa Gemini API cua ban.
   Email nhan thong bao da duoc dat co dinh trong Code.gs la thanhphuong09218@gmail.com.
5. Chay authorizeAndPrepare() mot lan, cap quyen tao Google Sheets va gui email.
6. Deploy > New deployment > Web app; Execute as: Me; Who has access: Anyone.
7. Sao chep URL ket thuc bang /exec.
8. Trong cac tep HTML, tim const API_URL='' trong ttv-chatbot-script va thay thanh URL /exec.
9. Tai len Cloudflare Pages toan bo noi dung thu muc sau khi giai nen.

KIEM THU SAU KHI CAU HINH
- Gui cau hoi trong chatbot va xac nhan AI tra loi.
- Gui lead thu voi thong tin test; kiem tra dong moi trong Google Sheets va email.
- Thu tren desktop va dien thoai; thu nut dong/mo, form, ket noi khi loi mang.
- Kiem tra GA4 Realtime/DebugView cac su kien tracking goc van con.
- Xoa lead test neu khong can.
