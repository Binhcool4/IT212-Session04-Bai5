## BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ - Fraud Detector)

### 1. Mô tả ngắn gọn ý đồ thiết kế quy trình 2 bước
Quy trình này áp dụng kỹ thuật **Tách biệt Mối quan tâm (Separation of Concerns)** trong việc ứng dụng AI sinh mã nguồn:
* **Bước 1 (Sinh mã - Functional Focus):** Ép AI tập trung hoàn toàn vào tính đúng đắn của logic nghiệp vụ (Functional Requirements) và xử lý lỗi dữ liệu (Edge Cases). Ở bước này, AI thường có xu hướng sử dụng thuật toán duyệt thô (Brute-force) với hai vòng lặp lồng nhau có độ phức tạp O(N^2) để giải quyết nhanh bài toán.
* **Bước 2 (Kiểm toán - Performance Focus):** Chuyển đổi vai trò của AI thành Chuyên gia tối ưu hiệu năng. Bằng cách chỉ ra điểm nghẽn O(N^2), chúng ta ép AI tư duy theo cấu trúc dữ liệu và thuật toán sâu hơn, áp dụng kỹ thuật Gom nhóm (Hashing/Grouping) và Sắp xếp (Sorting) để đưa độ phức tạp về ngưỡng O(N log N), đáp ứng được chuẩn hệ thống thực tế với lượng dữ liệu lớn.

---

### 2. Nội dung Prompt sinh mã nguồn (Bước  1)
"Bạn hãy đóng vai là một Lập trình viên Java Senior. Hãy tạo ra lớp `FraudDetector` với phương thức `public List<Transaction> detectFraud(List<Transaction> transactions)` cho ứng dụng FinTech 'SmartCheck'.
Quy tắc phát hiện giao dịch đáng ngờ:
1. Giá trị giao dịch > 100,000,000 VND.
2. Hai giao dịch liên tiếp trên cùng thẻ (`cardId`) tại 2 vị trí địa lý khác nhau trong vòng dưới 10 phút.
   Ràng buộc: Sử dụng Java 8 Date Time API (`LocalDateTime`, `Duration`). Xử lý chặn lỗi khi danh sách đầu vào bị null, rỗng, hoặc giao dịch bị thiếu trường `location`. Trả về danh sách các giao dịch bị gắn cờ."

---

### 3. Nội dung Prompt kiểm chứng chéo hiệu năng (Bước 2)
"Bạn hãy đóng vai là một Kỹ sư Tối ưu Thuật toán và Hiệu năng cao (Performance Engineer). Mã nguồn `FraudDetector` vừa tạo xử lý đúng logic nhưng đang sử dụng hai vòng lặp lồng nhau với độ phức tạp O(N^2). Nếu hệ thống nhận vào 10,000 giao dịch, nó sẽ bị thắt cổ chai (bottleneck).
Nhiệm vụ của bạn:
1. Phân tích ngắn gọn tại sao thuật toán O(N^2) lại kém hiệu quả trong trường hợp này.
2. Viết lại mã nguồn tối ưu hơn. Ràng buộc: Hãy dùng Java Stream API để gom nhóm (groupingBy) các giao dịch theo `cardId`, sau đó sắp xếp (sort) theo `timestamp` và chỉ dùng 1 vòng lặp so sánh lân cận để đưa độ phức tạp tổng thể về O(N log N)."

---

### 4. Minh chứng thực tế cuộc hội thoại (Text Log)

#### LƯỢT CHAT 1: Sinh mã nguồn (Functional Focus)
```text
[User]:
Bạn hãy đóng vai là một Lập trình viên Java Senior. Hãy tạo ra lớp `FraudDetector` với phương thức `public List<Transaction> detectFraud(List<Transaction> transactions)`... (như Prompt Bước 1).

[AI]:
Dưới đây là mã nguồn `FraudDetector` xử lý các quy tắc nghiệp vụ của SmartCheck:

```java
import java.time.Duration;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class FraudDetector {
    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        Set<Transaction> suspiciousTransactions = new HashSet<>();

        for (int i = 0; i < transactions.size(); i++) {
            Transaction t1 = transactions.get(i);
            
            // Xử lý dữ liệu thiếu
            if (t1.getLocation() == null) continue;

            // Quy tắc 1: Giao dịch vượt 100 triệu
            if (t1.getAmount() > 100_000_000) {
                suspiciousTransactions.add(t1);
            }

            // Quy tắc 2: Duyệt lồng O(N^2) tìm giao dịch bất thường
            for (int j = i + 1; j < transactions.size(); j++) {
                Transaction t2 = transactions.get(j);
                if (t2.getLocation() == null) continue;

                if (t1.getCardId().equals(t2.getCardId()) && !t1.getLocation().equals(t2.getLocation())) {
                    long minutesBetween = Math.abs(Duration.between(t1.getTimestamp(), t2.getTimestamp()).toMinutes());
                    if (minutesBetween < 10) {
                        suspiciousTransactions.add(t1);
                        suspiciousTransactions.add(t2);
                    }
                }
            }
        }
        return new ArrayList<>(suspiciousTransactions);
    }
}

#### LƯỢT CHAT 2: Kiểm chứng và Tối ưu (Performance Focus)
```text
[User]:
Bạn hãy đóng vai là một Kỹ sư Tối ưu Thuật toán và Hiệu năng cao (Performance Engineer). Mã nguồn `FraudDetector` vừa tạo xử lý đúng logic nhưng đang sử dụng hai vòng lặp lồng nhau với độ phức tạp O(N^2)... (như Prompt Bước 2).

[AI]:
**1. Phân tích điểm nghẽn hiệu năng O(N^2):**
Mã nguồn ở Bước 1 phải so sánh mỗi giao dịch với tất cả các giao dịch còn lại. Nếu danh sách có `N = 10,000` phần tử, số vòng lặp sẽ lên tới ~50 triệu thao tác. Việc này làm lãng phí CPU khổng lồ vì một thẻ (`cardId`) chỉ nên được kiểm tra chéo với chính lịch sử giao dịch của nó thay vì quét chéo với toàn bộ thẻ khác trong hệ thống.

**2. Mã nguồn tối ưu (O(N log N)):**
Để tối ưu, chúng ta sẽ phân mảnh dữ liệu (gom nhóm theo thẻ) và sắp xếp thời gian. Nhờ vậy, ta chỉ cần so sánh các giao dịch lân cận của từng thẻ.

```java
import java.time.Duration;
import java.util.*;
import java.util.stream.Collectors;

public class FraudDetector {
    
    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        Set<Transaction> suspicious = new HashSet<>();

        // Lọc thẻ vượt hạn mức > 100 triệu (Độ phức tạp O(N))
        transactions.stream()
                .filter(t -> t.getAmount() > 100_000_000)
                .forEach(suspicious::add);

        // Gom nhóm theo cardId và bỏ qua giao dịch thiếu Location
        Map<String, List<Transaction>> transactionsByCard = transactions.stream()
                .filter(t -> t.getLocation() != null)
                .collect(Collectors.groupingBy(Transaction::getCardId));

        // Kiểm tra logic thời gian/địa lý cho từng nhóm thẻ (Độ phức tạp O(N log N) do thao tác Sort)
        for (List<Transaction> cardTransactions : transactionsByCard.values()) {
            // Chỉ cần sort một lần theo thời gian
            cardTransactions.sort(Comparator.comparing(Transaction::getTimestamp));

            // Chỉ dùng 1 vòng lặp duyệt các cặp giao dịch lân cận
            for (int i = 0; i < cardTransactions.size() - 1; i++) {
                Transaction t1 = cardTransactions.get(i);
                Transaction t2 = cardTransactions.get(i + 1);

                if (!t1.getLocation().equals(t2.getLocation())) {
                    long minutesBetween = Math.abs(Duration.between(t1.getTimestamp(), t2.getTimestamp()).toMinutes());
                    if (minutesBetween < 10) {
                        suspicious.add(t1);
                        suspicious.add(t2);
                    }
                }
            }
        }

        return new ArrayList<>(suspicious);
    }
}