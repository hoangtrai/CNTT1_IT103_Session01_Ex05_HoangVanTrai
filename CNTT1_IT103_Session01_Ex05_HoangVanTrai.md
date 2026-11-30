
**Bước 1: 3 điểm hạn chế của sơ đồ cũ**

1.  **Không kiểm tra trạng thái đơn hàng (Vi phạm Heuristic #5 - Phòng ngừa lỗi):** Cho phép bấm đổi địa chỉ tự do kể cả khi tài xế đã lấy hàng và đang giao, dễ gây xung đột đơn và mất thời gian xử lý.
    
2.  **Thiếu lối thoát ở bước nhập địa chỉ (Vi phạm Heuristic #3 - Quyền kiểm soát của người dùng):** Không có nút Hủy hoặc Quay lại nếu khách đổi ý, ép người dùng phải thao tác tiếp hoặc thoát hẳn app.
    
3.  **Nhánh báo lỗi bị cụt (Vi phạm Heuristic #9 - Thông báo lỗi có lối ra):** Khi địa chỉ vượt quá 5 km chỉ hiện dòng chữ đỏ chung chung "Địa chỉ không hợp lệ" rồi dừng luôn, không giải thích lý do và không cho nhập lại.
    

**Bước 2: Các bước vẽ User Flow chuẩn trên FigJam**

_Quy ước hình khối trên FigJam: **Oval** (Bắt đầu / Kết thúc), **Hình chữ nhật** (Màn hình / Hành động), **Hình thoi** (Điều kiện rẽ nhánh), **Mũi tên** (Luồng đi kèm nhãn)._

1.  **[Oval]** Bắt đầu: Khách vào màn hình **Xem chi tiết đơn hàng**
    
2.  $\rightarrow$ **[Hình chữ nhật]** Khách bấm nút **Đổi địa chỉ**
    
3.  $\rightarrow$ **[Hình thoi]** Kiểm tra điều kiện: **Tài xế đã lấy hàng chưa?**
    
    -   _Nhánh [Rồi]:_ $\rightarrow$ **[Hình chữ nhật]** Khóa nút đổi địa chỉ & hiện thông báo gợi ý gọi tài xế/tổng đài $\rightarrow$ **[Oval]** Kết thúc (Giữ nguyên đơn).
        
    -   _Nhánh [Chưa]:_ $\rightarrow$ **[Hình chữ nhật]** Mở màn hình **Nhập địa chỉ mới**.
        
4.  Tại màn hình **Nhập địa chỉ mới**, chia làm 2 hướng:
    
    -   _Nếu khách bấm [Hủy / Quay lại]:_ $\rightarrow$ **[Hình chữ nhật]** Hủy thao tác, giữ nguyên địa chỉ cũ $\rightarrow$ **[Oval]** Kết thúc.
        
    -   _Nếu khách nhập xong và bấm [Xác nhận]:_ $\rightarrow$ **[Hình thoi]** Kiểm tra điều kiện: **Khoảng cách $\le 5$ km?**
        
5.  Tại hình thoi **Khoảng cách $\le 5$ km?**:
    
    -   _Nhánh [Không]:_ $\rightarrow$ **[Hình chữ nhật]** Hiện thông báo lỗi vượt quá bán kính 5 km $\rightarrow$ **Vẽ mũi tên vòng ngược lại** về bước **[Hình chữ nhật] Nhập địa chỉ mới** để khách chọn lại.
        
    -   _Nhánh [Có]:_ $\rightarrow$ **[Hình chữ nhật]** Hệ thống cập nhật địa chỉ mới $\rightarrow$ **[Hình chữ nhật]** Hiện thông báo "Đổi địa chỉ thành công" $\rightarrow$ **[Oval]** Kết thúc.
        

**Bước 3: Thông báo lỗi thân thiện (Heuristic #9)**

-   **Nội dung thông báo:** "Địa chỉ cách quán 7,2 km, vượt mức giao 5 km. Vui lòng chọn địa chỉ gần hơn."
    
-   **Số ký tự:** 79 ký tự (tính cả dấu cách và dấu chấm, đạt chuẩn $\le 80$ ký tự).
