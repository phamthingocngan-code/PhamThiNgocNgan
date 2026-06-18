# APP TÍNH THUẾ THU NHẬP CÁ NHÂN
def tinh_thue(thu_nhap):
    if thu_nhap <= 5000000:
        return thu_nhap * 0.05
    elif thu_nhap <= 10000000:
        return 250000 + (thu_nhap - 5000000) * 0.10
    else:
        return 750000 + (thu_nhap - 10000000) * 0.15

thu_nhap = float(input("Nhập thu nhập tính thuế: "))
thue = tinh_thue(thu_nhap)

print("Thuế phải nộp:", thue, "VNĐ")
