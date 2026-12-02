phân tích lỗi: báo cáo bảng giá

1. dòng lệnh làm đổi thứ tự niêm yết và cách sửa
- dòng prices.sort(reverse=True) trong hàm top_prices làm thay đổi trực tiếp thứ tự của list prices vì sort() sắp xếp tại chỗ
- cần tạo một list mới đã sắp xếp bằng sorted(prices, reverse=True), sau đó lấy k phần tử đầu tiên
- sau khi sửa, hàm có độ phức tạp thời gian o(n log n) và bộ nhớ phụ o(n) vì cần tạo list mới chứa tối đa n phần tử

2. chuyện gì xảy ra với ranked = prices.sort(reverse=True)
- phương thức sort() sắp xếp trực tiếp list prices và trả về giá trị none
- vì vậy, sau lệnh ranked = prices.sort(reverse=True), biến ranked nhận giá trị none
- lệnh return ranked[:k] sẽ gây lỗi vì không thể lấy lát cắt từ giá trị none
- cách đúng là dùng ranked = sorted(prices, reverse=True) rồi return ranked[:k]

3. bản sao trong average_price
- lệnh copy = prices[:] tạo một list mới chứa toàn bộ phần tử của prices
- với gian hàng có 100.000 sản phẩm, lệnh này tạo thêm 100.000 phần tử trong bộ nhớ
- hàm không cần bản sao vì chỉ đọc và cộng các giá trị, không sửa list đầu vào
- trước khi sửa, bộ nhớ phụ là o(n) do tạo list copy
- sau khi sửa, có thể duyệt trực tiếp prices, chỉ dùng biến tổng và biến đếm nên bộ nhớ phụ là o(1)

4. zerodivisionerror và cách sửa
- khi gọi average_price([]), list không có phần tử nên len(prices) bằng 0
- phép tính total / len(prices) trở thành phép chia cho 0 
- cần kiểm tra list rỗng trước khi thực hiện phép chia
- nếu prices rỗng thì trả về giá trị none

5. discounted = prices có tạo list mới không và lệnh làm giảm giá niêm yết
- lệnh discounted = prices không tạo list mới
- discounted và prices là hai tên cùng tham chiếu đến một list
- vòng lặp gán giá trị mới vào discounted[i] làm thay đổi trực tiếp phần tử tương ứng trong prices
- cụ thể, lệnh discounted[i] = discounted[i] * (100 - percent) // 100 là lệnh khiến giá niêm yết bị giảm
- vì hai biến cùng tham chiếu một list nên mọi thay đổi qua discounted cũng xuất hiện khi đọc prices

6. cách viết cheapest_after_discount với bộ nhớ phụ o(1)
- không cần tạo list chứa toàn bộ giá sau giảm vì mục tiêu chỉ là tìm giá thấp nhất
- có thể duyệt lần lượt từng giá, tính giá sau giảm ngay trong mỗi lượt và chỉ giữ lại giá thấp nhất hiện tại
- cách này không sửa prices, không tạo list mới và chỉ sử dụng một vài biến đơn

def cheapest_after_discount(prices, percent):
    cheapest = None

    for price in prices:
        discounted_price = price * (100 - percent) // 100

        if cheapest is None or discounted_price < cheapest:
            cheapest = discounted_price

    return cheapest
    
- mỗi phần tử được duyệt đúng một lần nên thời gian là o(n)
- chỉ dùng biến cheapest và discounted_price, không tạo list phụ nên bộ nhớ phụ là o(1)
- nếu list rỗng, hàm trả về none

7. bảng độ phức tạp sau khi sửa
hàm	thời gian	bộ nhớ phụ
top_prices	o(n log n)	o(n)
average_price	o(n)	o(1)
cheapest_after_discount	o(n)	o(1)
