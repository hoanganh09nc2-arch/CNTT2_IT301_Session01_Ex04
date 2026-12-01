# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

Dòng `prices.sort(reverse=True)` sắp xếp tại chỗ nên đổi chính list `prices`. Sửa:

```python
return sorted(prices, reverse=True)[:k]
```

`sorted()` tạo bản sao nên bộ nhớ phụ là O(n).

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

`sort()` trả về `None` nên `ranked` là `None`, và `ranked[:k]` báo lỗi `TypeError`. Ngoài ra `prices` vẫn bị sắp xếp lại.

## 3. Bản sao trong average_price

Tạo thêm 100.000 phần tử. Hàm không cần bản sao, chỉ cần duyệt thẳng `prices`. Bộ nhớ phụ: trước O(n), sau O(1).

## 4. ZeroDivisionError và cách sửa

List rỗng thì `len = 0`, phép chia cho 0 gây lỗi. Sửa: kiểm tra `if len(prices) == 0: return None` trước khi chia.

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

Không. `discounted` và `prices` là hai tên của cùng một list. Lệnh `discounted[i] = ...` ghi đè từng phần tử nên làm giảm giá niêm yết.

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

Duyệt từng giá, tính giá sau giảm thành một số và chỉ giữ số nhỏ nhất (biến `cheapest`). Không cần list giá sau giảm vì chỉ cần giá thấp nhất, không cần cả danh sách.

```python
cheapest = None
for p in prices:
    discounted = p * (100 - percent) // 100
    if cheapest is None or discounted < cheapest:
        cheapest = discounted
return cheapest
```

## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` | O(n log n) | O(n) |
| `average_price` | O(n) | O(1) |
| `cheapest_after_discount` | O(n) | O(1) |