**1. Chạy tay mã hiện tại**

Thêm YC01, YC02, YC03 rồi GAP1: waiting = YC01, YC02, YC03, GAP1.

- Serve 1: GAP1.
- Serve 2: YC03.
- Serve 3: YC02.
- Thêm YC04.
- Serve 4: YC04.
- Serve 5: YC01.
- Serve 6: báo lỗi IndexError vì hàng rỗng.

Mã hiện tại hoạt động giống Stack vì thêm và lấy ở cùng một đầu.

**2. Vì sao GAP1 vẫn ra đầu tiên**

GAP1 được thêm cuối cùng nên được pop ra trước. Nếu thêm yêu cầu thường sau GAP1 thì yêu cầu thường sẽ được phục vụ trước, sai yêu cầu ưu tiên.

**3. Cách sửa**

- add_urgent dùng appendleft.
- serve dùng popleft.

Thêm G1 rồi G2 thì G2 được phục vụ trước G1.

**4. Khi hàng rỗng**

Kiểm tra `if not self.waiting: return None` trước khi popleft. Không thêm None vào recent vì chưa phục vụ yêu cầu nào.

**5. Recent với maxlen**

Dùng appendleft thì phần tử cũ nhất ở cuối tự bị loại khi đủ 3 phần tử. Nếu dùng append thì cần đảo ngược danh sách khi trả về.

**6. Kiểm thử**

- Hàng rỗng: trả về None.
- G1, G2: phục vụ G2 trước.
- A, B, C, D, E: recent trả về E, D, C.
- A, B, G1, C: thứ tự phục vụ G1, A, B, C.

Các kết quả sau sửa đều đúng.

**7. Big-O**

- add: O(1).
- add_urgent: O(1).
- serve: O(1).
- recent_list: O(1) vì chỉ lấy tối đa 3 phần tử.