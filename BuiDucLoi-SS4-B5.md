Mô tả ngắn gọn ý đồ thiết kế quy trình 2 bước

Quy trình được chia thành 2 bước độc lập nhưng liên kết với nhau nhằm mô phỏng quy trình phát triển phần mềm thực tế:

Bước 1 – Sinh mã nguồn (Code Generation):
Mục tiêu là yêu cầu AI sinh ra phiên bản chức năng đúng nghiệp vụ trước tiên, ưu tiên tính chính xác của logic phát hiện giao dịch đáng ngờ và khả năng xử lý dữ liệu biên. Phiên bản đầu tiên có thể sử dụng cách tiếp cận đơn giản như duyệt lặp và chưa tối ưu hiệu năng.

Bước 2 – Kiểm chứng chéo hiệu năng (Performance Audit):
Mục tiêu là dùng AI như một chuyên gia kiểm toán thuật toán để đánh giá mã nguồn ở bước 1, phát hiện điểm nghẽn hiệu năng khi số lượng giao dịch lớn (10.000 phần tử) và yêu cầu AI tái cấu trúc sang giải pháp tối ưu hơn.

Ý tưởng này áp dụng kỹ thuật:

Prompt phân tầng (Layered Prompting)
Prompt lặp (Iterative Prompting)
Kiểm chứng chéo (Cross Audit)
BƯỚC 1 – Prompt sinh mã nguồn (Code Generation Prompt)

Bạn hãy đóng vai trò là Java Senior Backend Developer đang phát triển module bảo mật cho hệ thống FinTech "SmartCheck".

Nhiệm vụ:

Sinh mã nguồn Java cho lớp:

FraudDetector

với phương thức:

List<Transaction> detectFraud(List<Transaction> transactions)

Ngữ cảnh nghiệp vụ:

Quy tắc phát hiện giao dịch đáng ngờ:

Một giao dịch có giá trị vượt quá:
100000000 VND

thì lập tức bị gắn cờ đáng ngờ.

Nếu có hai giao dịch liên tiếp trên cùng một:
cardId

thực hiện ở hai địa điểm khác nhau và khoảng cách thời gian giữa chúng nhỏ hơn:

10 phút

thì cả hai giao dịch đều bị đánh dấu đáng ngờ.

Ví dụ:

Card: C001

09:00 Hanoi
09:08 Saigon

→ Cả hai giao dịch đều đáng ngờ.

Ràng buộc:

Sử dụng Java 8.
Sử dụng Java Date Time API:
LocalDateTime
Duration
Tạo class Transaction gồm:
String transactionId
String cardId
double amount
String location
LocalDateTime transactionTime
boolean suspicious
Xử lý dữ liệu lỗi biên:
transactions = null
danh sách rỗng
cardId null
location null hoặc rỗng
transactionTime null
Không làm phát sinh NullPointerException.
Trả về danh sách giao dịch sau khi cập nhật cờ:
suspicious=true
Trình bày:
Phần 1: Giải thích ngắn thuật toán
Phần 2: Mã Java hoàn chỉnh
Phần 3: Độ phức tạp thời gian
BƯỚC 2 – Prompt kiểm chứng chéo hiệu năng (Performance Audit Prompt)

Bạn hãy đóng vai trò là Performance Engineer và Algorithm Auditor.

Nhiệm vụ:

Phân tích mã FraudDetector được sinh ở bước trước.

Ngữ cảnh:

Hệ thống SmartCheck hiện xử lý:

10,000+ giao dịch

Mã hiện tại đang sử dụng cách duyệt lặp lồng nhau:

for(...)
   for(...)

để so sánh các giao dịch cùng cardId.

Yêu cầu:

Phân tích điểm nghẽn hiệu năng của thuật toán hiện tại.
Xác định độ phức tạp hiện tại.
Giải thích tại sao O(N²) gây chậm khi:
N = 10,000
Tối ưu thuật toán bằng cách:
Gom nhóm giao dịch theo:
cardId
Sắp xếp mỗi nhóm theo:
transactionTime
Chỉ so sánh giao dịch lân cận
Đưa độ phức tạp xuống:
O(NlogN)
Không thay đổi nghiệp vụ phát hiện gian lận.
Giữ Java 8.

Định dạng đầu ra:

Phần 1: Phân tích điểm nghẽn
Phần 2: Giải pháp tối ưu
Phần 3: Mã Java tối ưu hoàn chỉnh
Phần 4: So sánh độ phức tạp trước/sau
Minh chứng thực tế (Log chat mô phỏng)
Lượt chat 1 — Sinh mã nguồn lần đầu

User:

[Sao chép Prompt Bước 1]

AI:

Giải thích thuật toán:

Kiểm tra giao dịch >100 triệu.
Duyệt từng giao dịch.
Với mỗi giao dịch duyệt tiếp toàn bộ danh sách để tìm giao dịch cùng cardId.
Nếu khác location và chênh lệch <10 phút thì đánh dấu đáng ngờ.

Độ phức tạp:

O(N²)

Mã nguồn:

import java.time.Duration;
import java.util.List;

public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions){

        if(transactions==null || transactions.isEmpty()){
            return transactions;
        }

        for(Transaction t:transactions){

            if(t==null) continue;

            if(t.getAmount()>100000000){
                t.setSuspicious(true);
            }

            for(Transaction other:transactions){

                if(other==null || t==other){
                    continue;
                }

                if(t.getCardId()!=null &&
                   t.getCardId().equals(other.getCardId())){

                    long minutes=Math.abs(
                       Duration.between(
                          t.getTransactionTime(),
                          other.getTransactionTime()
                       ).toMinutes()
                    );

                    if(minutes<10 &&
                       !t.getLocation().equals(
                         other.getLocation()
                       )){

                        t.setSuspicious(true);
                        other.setSuspicious(true);
                    }
                }
            }
        }

        return transactions;
    }
}
Lượt chat 2 — Kiểm chứng chéo và tối ưu

User:

[Sao chép Prompt Bước 2]

AI:

Phân tích:

Thuật toán hiện tại:

O(N²)

Với:

N=10000

số phép so sánh xấp xỉ:

10000²
=
100000000

≈ 100 triệu lần kiểm tra.

Điểm nghẽn:

Duyệt lặp lồng nhau
So sánh dư thừa
So sánh nhiều giao dịch không cùng cardId

Giải pháp:

Gom nhóm theo cardId
Sort theo transactionTime
So sánh phần tử lân cận

Mã tối ưu:

import java.time.Duration;
import java.util.*;
import java.util.stream.Collectors;

public class FraudDetector {

    public List<Transaction> detectFraud(
            List<Transaction> transactions){

        if(transactions==null ||
           transactions.isEmpty()){

            return transactions;
        }

        for(Transaction t:transactions){

            if(t==null) continue;

            if(t.getAmount()>100000000){
                t.setSuspicious(true);
            }
        }

        Map<String,List<Transaction>> grouped=
        transactions.stream()
        .filter(Objects::nonNull)
        .filter(
            t->t.getCardId()!=null &&
            t.getTransactionTime()!=null
        )
        .collect(
            Collectors.groupingBy(
                Transaction::getCardId
            )
        );

        for(List<Transaction> group:
            grouped.values()){

            group.sort(
                Comparator.comparing(
                    Transaction::getTransactionTime
                )
            );

            for(int i=1;i<group.size();i++){

                Transaction prev=
                    group.get(i-1);

                Transaction current=
                    group.get(i);

                if(prev.getLocation()==null ||
                   current.getLocation()==null){

                    continue;
                }

                long minutes=
                Duration.between(
                    prev.getTransactionTime(),
                    current.getTransactionTime()
                ).toMinutes();

                if(minutes<10 &&
                   !prev.getLocation()
                        .equals(
                            current.getLocation()
                        )){

                    prev.setSuspicious(true);
                    current.setSuspicious(true);
                }
            }
        }

        return transactions;
    }
}

Độ phức tạp mới:

Grouping: O(N)

Sorting: O(NlogN)

Total: O(NlogN)

Kết luận: Quy trình hai bước này giúp AI không chỉ sinh ra mã nguồn đúng chức năng mà còn có cơ chế tự kiểm toán và tối ưu thuật toán, gần với quy trình phát triển phần mềm thực tế trong các hệ thống FinTech quy mô lớn.