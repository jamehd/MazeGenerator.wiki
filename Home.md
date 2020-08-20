MazeGenerator wiki!
# Phương pháp dựa trên lý thuyết đồ thị
Mê cung có thể tạo ra bằng cách bắt đầu với sự sắp xếp định trước của các ô với các vị trí tường giữa chúng. Sự sắp xếp định trước này có thể coi là một đồ thị liên thông với các cạnh đại diện cho các vị trí tường có thể có và các nút đại diện cho các ô. Mục đích của thuật toán tạo mê cung sau đó có thể coi là tạo một đồ thị con trong đó việc tìm ra một tuyến đường giữa 2 nút cụ thể là một thách thức.

Nếu đồ thị con không được kết nối, thì sẽ có những vùng của đồ thị bị lãng phí vì chúng không đóng góp vào không gian tìm kiếm. Nếu biểu đồ chứa các vòng lặp, thì có thể có nhiều đường dẫn giữa các nút đã chọn. Do đó, việc tạo mê cung thường được hiểu là tạo một cây khung ngẫu nhiên. Các vòng lặp có thể gây ra nhầm lẫn cho những người giải mê cung, có thể được đưa vào bằng cách thêm các cạnh ngẫu nhiên vào kết quả suốt quá trình của thuật toán.

Đầu tiên, máy tính tạo ra một biểu đồ phẳng ngẫu nhiên G được hiển thị bằng màu xanh làm và F giữa các ô được hiển thị bằng màu vàng. Thứ hai, máy tính đi qua F bằng cách sử dụng một thuật toán đã chọn, chẳng hạn Depth-First Search, tô màu đường dẫn là màu đỏ. Trong quá trình duyệt, bất cứ khi nào cạnh màu đỏ vượt qua cạnh màu xanh lam, cạnh màu xanh làm sẽ bị loại bỏ. Cuối cùng, khi tất cả đỉnh của F đã được thăm, F sẽ bị xóa và hai cạnh từ G, một cho lối vào và một cho lối ra cũng bị xóa.

## Randomized Depth-First Search
Thuật toán này cũng giống như thuật toán đệ quy dấu vết.
Thường được thực hiện với Stack, các tiếp cận này là cách đơn giản nhất để tạo ra mê cung. Coi không gian mê cung là một lưới các ô, mỗi ô bắt đầu bằng bốn bức tường. Bắt đầu từ 1 ô ngẫu nhiên, sau đó máy tính sẽ chọn một ô ngẫu nhiên lân cận chưa được truy cập. Máy tính loại bỏ bức tường giữa 2 ô và đánh dấu ô mới là đã được thăm và thêm nó vào ngăn xếp để tạo điều kiện cho việc bẻ khóa ngược. Máy tính tiếp tục quá trình này, với một ô không có người hàng xóm không được giám sát được coi là ngõ cụt. Khi ở ngõ cụt, nó đi qua đường dẫn cho đến khi nó đến một ô có người hàng xóm không được truy cập, tiếp tục tạo đường dẫn bằng cách truy cập vào ô mới này. Quá trình này tiếp tục cho đến khi mọi ô đã được truy cập khiến máy tính quay ngược trở lại tất cả các ô bắt đầu.
Thuật toán này liên quan đến đệ quy sâu có thể gây ra sự cố tràn ngăn xếp trên một số kiến trúc máy tính. Thuật toán có thể được sắp xếp thành một vòng lặp bằng cách lưu trữ thông tin quay lui trong chính mê cung. Điều này cũng cung cấp một cách nhanh chóng để hiện thị một giải pháp, bằng cách bắt đầu tại bất kỳ điểm nhất định nào và quay lại từ đầu.
Độ lệch đoạn ngang.
Các mê cung được tạo ra bằng tìm kiếm theo chiều sâu có hệ số phân nhánh thấp và chứa nhiều hành lang dài, bởi vì thuật toán khám phá càng xa càng tốt dọc theo mỗi nhánh trước khi bẻ khó ngược.
### Recursive Implementation
