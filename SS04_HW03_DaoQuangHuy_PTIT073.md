# Bài 3: Đọc hiểu & Dò lỗi qua Prompt

## Phân tích lý do prompt thô dễ bỏ sót lỗi

Prompt chung chung như:

> "Mã này bị lỗi gì?"

dễ khiến AI bỏ sót lỗi logic vì đoạn code không có lỗi cú pháp và vẫn biên dịch bình thường. Trình biên dịch Java không cảnh báo vấn đề này vì về mặt cú pháp, vòng lặp `for` và điều kiện `if (arr[i] == arr[j])` đều hợp lệ.

Lỗi nằm ở logic biên của vòng lặp bên trong:

```java
for (int j = i; j < arr.length; j++)
```

Khi `j` bắt đầu từ `i`, phần tử `arr[i]` sẽ được so sánh với chính nó ngay ở lần lặp đầu tiên. Vì `arr[i] == arr[i]` luôn đúng, hàm sẽ trả về `arr[0]` ngay lập tức, kể cả khi mảng không có phần tử trùng lặp.

Nếu prompt không cung cấp ca kiểm thử cụ thể, AI có thể chỉ đọc lướt cấu trúc vòng lặp, thấy code "có vẻ hợp lý" và không phát hiện lỗi. Đặc biệt, lỗi này là lỗi nghiệp vụ và lỗi thuật toán, không phải lỗi compile-time.

## Nội dung Prompt tối ưu mới

```text
Hãy đóng vai trò là một Code Auditor chuyên phân tích lỗi logic trong mã Java.

Tôi có đoạn code Java dùng để tìm phần tử trùng lặp đầu tiên trong một mảng số nguyên:

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}

Ca kiểm thử cụ thể:
- Input: {1, 2, 3, 4}
- Kết quả mong muốn: null vì không có phần tử trùng lặp.
- Kết quả thực tế hiện tại: 1.

Yêu cầu:
1. Phân tích nguyên nhân vì sao hàm luôn trả về phần tử đầu tiên của mảng.
2. Sửa lại mã nguồn bằng cách sử dụng HashSet để phát hiện phần tử trùng lặp.
3. Cải thiện độ phức tạp thời gian từ O(N^2) xuống O(N).
4. Giữ kiểu trả về là Integer và trả về null nếu không có phần tử trùng lặp.
5. Trả về mã nguồn Java hoàn chỉnh trong khối code markdown và giải thích ngắn gọn bằng tiếng Việt.
```

## Mã nguồn Java đã sửa sử dụng HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {
        if (arr == null || arr.length == 0) {
            return null;
        }

        Set<Integer> seenNumbers = new HashSet<>();

        for (int number : arr) {
            if (seenNumbers.contains(number)) {
                return number;
            }

            seenNumbers.add(number);
        }

        return null;
    }
}
```

## Giải thích

Đoạn code mới dùng `HashSet` để lưu các phần tử đã gặp. Khi duyệt mảng, nếu một số đã tồn tại trong `seenNumbers`, nghĩa là số đó là phần tử trùng lặp đầu tiên được phát hiện theo thứ tự duyệt từ trái sang phải.

Độ phức tạp thời gian trung bình là `O(N)` vì thao tác `contains` và `add` của `HashSet` thường có độ phức tạp `O(1)`. Độ phức tạp không gian là `O(N)` trong trường hợp phải lưu toàn bộ các phần tử khác nhau.
