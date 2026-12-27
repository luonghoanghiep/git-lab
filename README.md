1. Mô tả bài toán

   Nhận vào (Input):
Số tiền hóa đơn gốc do người dùng nhập
Lựa chọn mua thẻ (A, B, hoặc bất kỳ chữ nào khác như Khong) do người dùng nhập
   Trả ra (Output):
In ra màn hình thông tin giới thiệu các hạng thẻ.
In ra thông báo về mức giảm giá và phí làm thẻ tương ứng với lựa chọn.
In ra tổng số tiền cuối cùng cần thanh toán (có định dạng phân cách hàng nghìn và không có phần thập phân).

2. Sơ đồ gọi hàm, Docstring

   # Hàm 1: Giới thiệu phí và mức giảm của hai hạng thẻ
def gioi_thieu():
    print("--- CHƯƠNG TRÌNH THẺ THÀNH VIÊN ---")
    print("1. Hạng A: Phí 200.000đ/năm - Giảm 25% hóa đơn")
    print("2. Hạng B: Phí 100.000đ/năm - Giảm 10% hóa đơn")

# Hàm 2: Hỏi khách muốn chọn hạng nào (trả về 'A', 'B' hoặc 'K' nếu không mua)
def chon_hang_the():
    chon = input("Bạn có muốn mua thẻ không? (Nhập A, B hoặc Khong): ")
    return chon


# Hàm 3: Tính tiền phải trả sau giảm giá (tính cả phí làm thẻ nếu có)
def tinh_tien(hang_the, gia_hoa_don):
    if hang_the == "A":
        phi_the = 200000
        giam_gia = gia_hoa_don * 0.25
        tong_tien = (gia_hoa_don - giam_gia) + phi_the
        print("Bạn được giảm 25%. Phí làm thẻ là 200.000đ.")

    elif hang_the == "B":
        phi_the = 100000
        giam_gia = gia_hoa_don * 0.10
        tong_tien = (gia_hoa_don - giam_gia) + phi_the
        print("Bạn được giảm 10%. Phí làm thẻ là 100.000đ.")

    else:
        tong_tien = gia_hoa_don
        print("Bạn không mua thẻ. Không được giảm giá.")

    return tong_tien


# --- CHƯƠNG TRÌNH CHÍNH ---
# việc 1
gioi_thieu()

# Nhập giá trị hóa đơn gốc của khách
so_tien_goc = float(input("\nNhập số tiền hóa đơn của bạn (VNĐ): "))

# việc 2
loai_the = chon_hang_the()

# việc 3 và in kết quả
ket_qua = tinh_tien(loai_the, so_tien_goc)
print(f"--> Tổng số tiền bạn cần thanh toán là: {ket_qua:,.0f} VNĐ")

3. 
