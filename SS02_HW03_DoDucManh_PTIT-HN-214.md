# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)

## 1. Giải thích nguyên lý sinh lỗi ảo giác của AI

Hiện tượng Hallucination xảy ra khi AI tạo ra thông tin nghe có vẻ hợp lý nhưng thực tế không chính xác. Trong trường hợp này, người dùng đã đưa vào prompt tên phương thức `StringUtils.hasSpecialCharacters()` và ngầm khẳng định rằng phương thức đó tồn tại trong Apache Commons Lang.

Do mô hình AI hoạt động dựa trên xác suất dự đoán từ tiếp theo thay vì kiểm tra trực tiếp mã nguồn thư viện, AI có thể tin rằng đây là một API có thật và sinh ra mã sử dụng phương thức đó. Kết quả là chương trình không thể biên dịch vì phương thức không tồn tại.

Nguyên nhân chính:

- Prompt chứa thông tin sai lệch làm AI bị "mớm mồi".
- AI không tự động xác minh API với tài liệu chính thức.
- Tên phương thức nghe hợp lý nên AI dễ suy diễn rằng nó tồn tại.
- Người dùng không yêu cầu AI chứng minh nguồn gốc hoặc tài liệu của API được sử dụng.

Vì vậy khi làm việc với AI trong lập trình, cần yêu cầu sử dụng API chính thức và giải thích nguồn tài liệu tham khảo để hạn chế Hallucination.

---

## 2. Prompt tối ưu mới

```text
Hãy viết một hàm Java kiểm tra xem chuỗi đầu vào có chứa ký tự đặc biệt hay không.

Yêu cầu:

- Chỉ sử dụng API chính thức của Java Standard Library hoặc thư viện phổ biến có tài liệu chính thức.
- Không được tự tạo hoặc giả định sự tồn tại của bất kỳ phương thức nào.
- Trước khi viết code, hãy nêu rõ lớp, phương thức hoặc biểu thức được sử dụng và giải thích tại sao chúng tồn tại.
- Dẫn nguồn tài liệu chính thống (Oracle Java Documentation hoặc tài liệu chính thức của thư viện được sử dụng).
- Viết mã nguồn Java hoàn chỉnh.
- Giải thích ngắn gọn cách hoạt động của chương trình.
- Nếu không chắc chắn về sự tồn tại của API nào đó, hãy nêu rõ thay vì tự suy đoán.
```

---

## 3. Mã nguồn Java do AI sinh ra sau khi chạy Prompt mới

```java
import java.util.regex.Pattern;

public class SpecialCharacterChecker {

    // Kiểm tra chuỗi có chứa ký tự đặc biệt hay không
    public static boolean hasSpecialCharacter(String input) {

        if (input == null || input.isEmpty()) {
            return false;
        }

        Pattern pattern = Pattern.compile("[^a-zA-Z0-9\\s]");

        return pattern.matcher(input).find();
    }

    public static void main(String[] args) {

        System.out.println(hasSpecialCharacter("HelloWorld"));     // false
        System.out.println(hasSpecialCharacter("Hello@World"));    // true
        System.out.println(hasSpecialCharacter("Java123"));        // false
        System.out.println(hasSpecialCharacter("Java#2025"));      // true
    }
}
```

### Cơ sở sử dụng API

Chương trình sử dụng lớp `java.util.regex.Pattern` và `Matcher` thuộc Java Standard Library để kiểm tra chuỗi bằng biểu thức chính quy.

Tài liệu chính thức:

- Oracle Java Documentation: `java.util.regex.Pattern`
- Oracle Java Documentation: `java.util.regex.Matcher`

Biểu thức `[^a-zA-Z0-9\\s]` có ý nghĩa tìm bất kỳ ký tự nào không phải chữ cái, chữ số hoặc khoảng trắng. Nếu tìm thấy ít nhất một ký tự như `@`, `#`, `$`, `%`,... thì hàm trả về `true`.