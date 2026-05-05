

|tiêu chí|OR|IN|
|-|-|-|
|code sạch |dài dòng, lạp lại|ngắn gọn, rõ ràng|
|khả năng mở rộng|rất khó|chỉ them phần tử vào list|
|hiệu năng|gần như tương đương|gần như tương đương|





Vậy: Với DB hiện đại (MySQL, PostgreSQL), IN thường được optimizer rewrite thành OR nội bộ.

Performance không phải vấn đề chính, mà là maintainability.

