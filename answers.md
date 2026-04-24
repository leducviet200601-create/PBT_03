1. Inline CSS
Ví dụ:
<p style="color: red; font-size: 20px;">
    Xin chào
</p>
Ưu điểm:
    Viết nhanh, áp dụng trực tiếp lên 1 phần tử
    Phù hợp chỉnh sửa nhanh
Nhược điểm:
    Khó bảo trì khi dự án lớn
    Làm HTML rối, khó đọc
    Không tái sử dụng được
Khi dùng:
    Test nhanh
    Demo nhỏ hoặc chỉnh sửa tạm thời
2. Internal CSS
Ví dụ:
<!DOCTYPE html>
<html>
<head>
    <style>
        p {
            color: blue;
            font-size: 18px;
        }
    </style>
</head>
<body>
    <p>Xin chào</p>
</body>
</html>
Ưu điểm:
    Gọn trong 1 file HTML
    Dễ dùng cho bài tập hoặc website nhỏ
Nhược điểm:
    Không dùng lại cho nhiều trang
    File HTML dài và khó quản lý khi lớn
Khi dùng:
    Website nhỏ
    Bài tập HTML/CSS
3.External CSS
Ví dụ:
HTML:

<link rel="stylesheet" href="style.css">

CSS (style.css):

p {
    color: green;
    font-size: 18px;
}

Ưu điểm:
    Tái sử dụng cho nhiều trang
    Dễ bảo trì, code sạch
    Chuẩn cho dự án thực tế
Nhược điểm:
    Cần thêm file CSS riêng
    Có thể tăng số request tải trang
Khi dùng:
    Website lớn
    Dự án thực tế, nhiều trang 


4. Nếu 1 element có cả 3 cách CSS cùng áp dụng thì cách nào thắng?
    Inline CSS thắng vì nó nằm trực tiếp trong thẻ HTML nên có độ ưu tiên cao nhất trong cơ chế CSS Cascade. Khi có xung đột, trình duyệt sẽ ưu tiên style “gần phần tử nhất”.

Câu A2:
1. h1
Chọn: ShopTLU
2. .price
Chọn:
25.990.000đ
45.990.000đ
3. #app header
Chọn:
<header class="top-bar dark"> (bao gồm toàn bộ phần header) → ShopTLU → Home, Products, About
4. nav a:first-child
Chọn: Home
5. .product.featured h2
Chọn: MacBook Pro
6. article > p
Chọn:
25.990.000đ
Mô tả sản phẩm... (iPhone 16)
45.990.000đ
Mô tả sản phẩm... (MacBook Pro)
7. a[href="/"]
Chọn: Home
8. .top-bar.dark h1
Chọn: ShopTLU

Câu A3:
Trường hợp 1: content-box (mặc định)
.box-1 {
    width: 400px;
    padding: 20px;
    border: 5px solid black;
    margin: 10px;
}

Chiều rộng hiển thị (content):
= 400px

Chiều rộng thực tế (bao gồm padding + border):
= 400 + (20×2) + (5×2)
= 400 + 40 + 10
= 450px

Không gian chiếm trên trang (bao gồm margin):
= 450 + (10×2)
= 450 + 20
= 470px

Trường hợp 2: border-box
.box-2 {
    box-sizing: border-box;
    width: 400px;
    padding: 20px;
    border: 5px solid black;
    margin: 10px;
}

Chiều rộng hiển thị:
= 400px (bao gồm cả padding + border)

Kích thước content thực tế:
= 400 - (20×2) - (5×2)
= 400 - 40 - 10
= 350px

Không gian chiếm trên trang (bao gồm margin):
= 400 + (10×2)
= 400 + 20
= 420px

Trường hợp 3: Margin collapse
.box-a { margin-bottom: 25px; }
.box-b { margin-top: 40px; }

Khoảng cách giữa box-a và box-b:
= 40px

Giải thích:
Không phải 65px vì CSS áp dụng hiện tượng margin collapsing. Khi hai phần tử block theo chiều dọc có margin chạm nhau, trình duyệt sẽ không cộng lại mà chỉ lấy giá trị lớn hơn.

Nâng cao
.box-a { margin-bottom: -10px; }
.box-b { margin-top: 40px; }

Khoảng cách giữa hai box:
= 40 + (-10)
= 30px.

Câu A4:
1. Tính specificity (a, b, c)
Rule A
    p { color: black; }
    Specificity: (0, 0, 0, 1)
Rule B
    .price { color: blue; }
    Specificity: (0, 0, 1, 0)
Rule C
    #main-price { color: red; }
    Specificity: (0, 1, 0, 0)
Rule D
    p.price { color: green; }
    Specificity: (0, 0, 1, 1)
2. Xác định màu của element
Element:
<p class="price" id="main-price">
So sánh specificity:
Rule A: (0,0,0,1)
Rule B: (0,0,1,0)
Rule C: (0,1,0,0)
Rule D: (0,0,1,1)

Rule có specificity cao nhất là Rule C → (0,1,0,0)

Màu hiển thị: RED

3. Trường hợp có inline style
<p class="price" id="main-price" style="color: orange;">
Inline style có specificity: (1,0,0,0)
So sánh:
Inline style: (1,0,0,0)
Rule C: (0,1,0,0)
Màu hiển thị: ORANGE

4. Trường hợp Rule A có !important
p { color: black !important; }
Quy tắc:
!important có độ ưu tiên cao hơn specificity thông thường
Khi so sánh, các rule không important sẽ bị bỏ qua

So sánh:
Rule A: black !important
Rule C: red (không important)
 Màu hiển thị: BLACK

Phần C 
Câu c1 :
1. Tính chiều rộng thực tế (content-box)
Sidebar
    width: 300px;
    padding: 20px;
    border: 1px solid;
    Padding: 20px + 20px = 40px
    Border: 1px + 1px = 2px

Chiều rộng thực tế:
= 300 + 40 + 2
= 342px

Content
    width: 660px;
    padding: 30px;
    border: 1px solid;
    Padding: 30px + 30px = 60px
    Border: 1px + 1px = 2px

Chiều rộng thực tế:
= 660 + 60 + 2
= 722px
 Tổng chiều rộng 2 khối
    Sidebar: 342px
    Content: 722px
 Tổng:
= 342 + 722
= 1064px
2. Giải thích vì sao layout bị vỡ

Container chỉ rộng:
960px
Nhưng tổng 2 cột là:
1064px
Vượt quá 960px
 Nguyên nhân chính:
width chỉ tính content (content-box)
padding + border làm tăng kích thước thực tế
tổng vượt container → content bị rớt xuống dòng

3. Cách sửa
Cách 1: dùng border-box (khuyên dùng)
* {
    box-sizing: border-box;
}
Khi đó:
width 300px và 660px sẽ bao gồm padding + border
không bị cộng thêm kích thước
Layout sẽ không bị vỡ
Cách 2: không dùng border-box (tính lại width)

Giữ content-box và sửa width:
Sidebar:
width: 300px;
padding: 20px;
border: 1px solid;
Content:
width: 618px; /* 660 - 30*2 - 1*2 */
padding: 30px;
border: 1px solid;

Phần B 
Câu B1 :
## Selectors sử dụng trong bài
1. Element selector: body, header, footer, table
2. Class selector: .active
3. Universal selector: *
4. Descendant selector: nav a
5. Pseudo-class: :hover, :nth-child(even)
6. Class + element: nav a.active

Câu B2 :
## Phần 1 — Box Model
Hộp 1 (content-box):
- width thực tế = 300 + 40 + 10 = 350px (padding + border)
(giá trị chính xác đo bằng DevTools)

Hộp 2 (border-box):
- width thực tế = 300px

## Giải thích:
- content-box: width chỉ tính content, padding + border bị cộng thêm
- border-box: width bao gồm cả padding + border → không bị tăng kích thước

## Phần 2 — Layout 3 cột
Nếu KHÔNG dùng border-box:
- Sidebar: 250 + padding (30) = 280px
- Content: 500 + padding (40) = 540px
- Ads: 250 + padding (30) = 280px

Tổng = 1100px > 1000px → layout bị vỡ

Nếu dùng border-box:
- Tổng vẫn = 1000px
→ layout không bị vỡ

## Kết luận:
border-box giúp giữ kích thước chính xác trong layout

Câu B3 :
## 1. Specificity từng rule

1. p → (0,0,0,1)
2. .text → (0,0,1,0)
3. .highlight → (0,0,1,0)
4. p[class] → (0,0,1,1)
5. body p → (0,0,0,2)
6. .text.highlight → (0,0,2,0)
7. p.text → (0,0,1,1)
8. #demo → (0,1,0,0)
9. #demo.text → (0,1,1,0)
10. p#demo.text → (0,1,1,1)

## 2. Kết quả cuối cùng
 Element hiển thị màu: Đen
## 3. Giải thích

- Rule #10 có specificity cao nhất: (0,1,1,1)
- ID (#demo) luôn mạnh hơn class và element
- CSS chọn rule có specificity cao nhất → ghi đè tất cả
## 4. Thay đổi thứ tự rules có ảnh hưởng không?
 KHÔNG ảnh hưởng
## 5. Giải thích
- Khi không dùng !important
- CSS ưu tiên specificity trước, không phải thứ tự
- Rule nào specificity cao hơn sẽ thắng dù nằm trước hay sau
![alt text](image-1.png)