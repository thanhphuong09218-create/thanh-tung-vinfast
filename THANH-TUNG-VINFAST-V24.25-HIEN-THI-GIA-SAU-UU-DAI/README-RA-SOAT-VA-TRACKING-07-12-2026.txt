THANH TUNG VINFAST - BAN RA SOAT VA TRACKING 07/12/2026

1. Pham vi
- 33 trang HTML: trang chu, bang gia/uu dai, 6 trang dong xe va 25 trang chi tiet xe.
- Giu nguyen noi dung va bo cuc da duoc chot trong goi nguon 05/12/2026.
- Giu anh QR Zalo ca nhan zalo-qr-thanh-tung.webp va cac README/script kiem tra goc.

2. Dieu chinh ky thuat trong dot nay
- Chuan hoa tracking click_call va click_zalo tren ca 33 trang.
- Loai bo tinh trang co hai bo lang nghe click_call tren 27 trang, co the lam ghi nhan trung lap mot lan bam goi.
- 6 trang dong xe duoc bo sung bo tracking lead cung quy tac voi cac trang con lai.
- Su kien open_zalo_widget va click_zalo_app duoc giu nguyen.

3. Cac su kien GA4 dang co trong ma nguon
- click_call: khach bam vao lien ket tel:. Day la luot bam, khong phai cuoc goi da ket noi.
- click_zalo: khach bam truc tiep vao lien ket zalo.me.
- open_zalo_widget: khach mo khung Zalo tren website.
- click_zalo_app: khach bam nut Chat bang Zalo trong khung.
- Cac su kien cong cu nhu loan_calculator_use, onroad_estimate_use va usage_cost_estimate_use duoc giu nguyen o trang co cong cu.

4. Thong tin can luu y
- GA4 Cloudflare: G-CTKFHSYC9M.
- Goi nay chua duoc deploy len Cloudflare Pages. Can tai len/deploy toan bo noi dung goi nay, khong chi rieng index.html.
- Chua the cau hinh Google Ads conversion that khi chua co Conversion ID dang AW-... va Conversion Label tu tai khoan Google Ads.
- Sau deploy, can thu tren dien thoai va may tinh, sau do xem GA4 DebugView/Realtime de xac nhan cac su kien.

5. Kiem tra can thuc hien sau deploy
- Mo website tren Android/iPhone: bam Gọi, mo khung Zalo, bam Chat bang Zalo va quet QR.
- Bam thu tren trang chu, bang gia, trang dong xe va trang chi tiet.
- Trong GA4, kiem tra click_call, click_zalo, open_zalo_widget, click_zalo_app.
- Khong danh dau click_call la cuoc goi thanh cong; neu can do cuoc goi ket noi, can giai phap call tracking rieng.


6. Dieu chinh bo sung trong ban V3
- Sua nut gui dang ky lai thu: mo truc tiep Zalo Thanh Tung (https://zalo.me/0987796191), khong mo lai mot tab website voi fragment #ttv-zalo-open.
- Khi khach dien du ho ten va so dien thoai va bam gui, GA4 ghi nhan su kien generate_lead voi lead_source=test_drive_form va vehicle_model; khong gui ho ten/so dien thoai len GA4.
- Ghi nhan click_zalo cho hanh dong mo Zalo tu bieu mau.
- Van can kiem tra tren trinh duyet/di dong thuc te sau khi deploy; chua co Google Ads Conversion ID/Label.
