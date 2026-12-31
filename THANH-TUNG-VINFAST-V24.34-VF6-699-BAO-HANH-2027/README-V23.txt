THANH TUNG VINFAST – V23 CHATBOT GIỮ ĐÚNG MẪU XE + CHÍNH SÁCH BẢO HÀNH

Nền: V22 minh bạch trả góp + đo lường chatbot.

SỬA CHATBOT
- Backend nhận context hiện tại từ website và đưa context vào chỉ dẫn của AI.
- Nếu khách đã chọn mẫu xe, chatbot phải giữ đúng mẫu; không đổi sang danh sách gợi ý gia đình/dịch vụ.
- Nếu khách trả thẳng, không hỏi tiền trả trước, kỳ hạn vay hoặc lãi suất.
- Không lặp câu hỏi đã được khách trả lời.

BẢO HÀNH
- Bổ sung mục bảo hành riêng trên từng trang xe chi tiết.
- Tách thời hạn bảo hành xe và pin cao áp; ghi rõ tùy điều kiện nào đến trước.
- Có lưu ý riêng với nhóm xe có điều kiện bảo hành thương mại theo công bố VinFast.
- VF2 và VF Wild Comfort không tự gán thời hạn khi chưa có dữ liệu chính thức phù hợp; yêu cầu đối chiếu VIN/sổ bảo hành.
- Nguồn chính thức: https://vinfastauto.com/vn_vi/chinh-sach-bao-hanh-oto

KIỂM TRA
- ZIP giữ nguyên toàn bộ cấu trúc V22 và backend Apps Script.
- Đã thêm khối bảo hành vào: 25 trang xe chi tiết.
- Cần cập nhật/deploy lại cả website V23 và Apps Script Code.gs (deploy phiên bản mới) để quy tắc chatbot mới có hiệu lực.
- Sau khi deploy, test: “Tôi muốn mua VF5 Plus, đi gia đình, trả thẳng” và “Chính sách bảo hành VF5 Plus thế nào?”.


CAP NHAT SAU KHI KIEM TRA SHEET HIEN TAI
- Ban ZIP nay da sua loi frontend xoa mau xe khi khach noi nhu cau gia dinh/dich vu.
- Backend Code.gs da duoc chinh de dung lai SHEET_ID hien tai va giu nguyen 11 cot du lieu.
- Can dan CHATBOT-BACKEND/Code.gs vao project Apps Script hien tai, them Script Property GEMINI_API_KEY, cap quyen va Deploy > Manage deployments > Edit > New version.
- Website da giu URL Web App hien tai; sau khi deploy backend cung URL, khong can doi API_URL tren website.


CAP NHAT CHATBOT TRA GOP DONG BO LAI SUAT (BAN NANG CAP)
- Chatbot doc danh sach ngan hang va lai suat truc tiep tu select #loan-bank tren index.html; khong tao bang lai suat thu hai.
- Ho tro nhap ty le tra truoc (20/30/40/50%) hoac so tien; tinh tren gia sau phuong an uu dai Vi Tuong Lai Xanh + ho tro them trong bang gia.
- Sau khi co mau xe, phien ban, tra truoc va ky han, chatbot hoi chon ngan hang; TPBank yeu cau chon dung goi 6/12 thang. Ngan hang tu nhap yeu cau khach cung cap lai suat da duoc bao.
- Luong tra gop duoc xu ly bang logic xac dinh tren website de tranh AI tu y thay doi so lieu; luong hoi dap khac van dung Gemini.
- Cac goi co ky uu dai chi duoc ghi ro so thang uu dai; kich ban tinh toan neu gia dinh lai suat khong doi suot ky phai duoc canh bao la tham khao, khong phai bao gia ngan hang.
- Backend Code.gs duoc bo sung chi dan su dung dung danh sach lai suat gui tu website; giu nguyen SHEET_ID, EMAIL_NOTIFY va 11 cot Google Sheets.
- Sau khi cap nhat Cloudflare Pages, dan CHATBOT-BACKEND/Code.gs vao project Apps Script hien tai va Deploy > Manage deployments > Edit > New version. URL /exec tren website duoc giu nguyen.
