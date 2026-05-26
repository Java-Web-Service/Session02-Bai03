Phần 1 - Phân tích logic
1. Vai trò của HTTP Status Codes trong việc xây dựng Robust API
   HTTP Status Codes chính là "ngôn ngữ giao tiếp quốc tế" giữa Server (Backend) và Client (Frontend/App). Thay vì ép Client phải đọc hiểu nội dung rườm rà bên trong body (như chuỗi báo lỗi), Status Codes giúp Client biết ngay lập tức kết quả của request chỉ bằng 3 chữ số:

2xx: Thành công

4xx: Client gửi sai hoặc đòi hỏi thứ không tồn tại (Lỗi do người dùng).

5xx: Server đang error hoặc sập nguồn (Lỗi do hệ thống).

2. Hậu quả của việc trả về null thay vì 404 Not Found
   Nếu một mặt hàng không tồn tại mà ní lại trả về null kèm theo mã 200 OK, Client sẽ bị "lừa".

Trình duyệt/App thấy 200 OK nên tưởng là thành công, liền lôi cái null đó ra để đọc thuộc tính (ví dụ: item.name).

Ứng dụng client văng lỗi NullPointerException 

Nếu trả về 404 Not Found, các thư viện HTTP của Client (như Axios, Fetch) sẽ tự động ném luồng xử lý vào khối catch (error), giúp hiển thị thông báo "Không tìm thấy sản phẩm" một cách mượt mà và an toàn.

3. Tại sao cần Jackson Dataformat XML cho Content Negotiation?
   Mặc định, Spring Boot sử dụng thư viện Jackson để chuyển đổi (serialize) các object Java thành JSON. Tuy nhiên, nó không biết cách chuyển Java thành XML. Bằng cách thêm dependency jackson-dataformat-xml, ban đang dạy cho Spring Boot thêm một "ngoại ngữ" mới. Từ đó, dựa vào thẻ Accept trên Header của request (mà client gửi lên), Spring Boot sẽ linh hoạt "phiên dịch" data sang JSON hoặc XML tương ứng.

Phần 2 - Thực thi (Tối ưu API Quản lý Items)
Bước 1: Thêm Dependency (Vào file pom.xml)
Để API có thể trả về XML, thêm gói này vào:

XML
<dependency>
<groupId>com.fasterxml.jackson.dataformat</groupId>
<artifactId>jackson-dataformat-xml</artifactId>
</dependency>
Bước 2: Viết Code Controller và Model
import com.fasterxml.jackson.dataformat.xml.annotation.JacksonXmlRootElement;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.concurrent.atomic.AtomicLong;

@RestController
// Khai báo API này hỗ trợ xuất ra cả JSON và XML
@RequestMapping(value = "/api/items", produces = {MediaType.APPLICATION_JSON_VALUE, MediaType.APPLICATION_XML_VALUE})
public class ItemController {

    private List<Item> items = new ArrayList<>();
    private AtomicLong nextId = new AtomicLong(1);

    // Thêm Annotation này để định danh thẻ gốc khi xuất ra XML
    @JacksonXmlRootElement(localName = "Item")
    static class Item {
        private Long id;
        private String name;
        private Double price;

        public Item() {}
        public Item(Long id, String name, Double price) {
            this.id = id; this.name = name; this.price = price;
        }

        public Long getId() { return id; }
        public void setId(Long id) { this.id = id; }
        public String getName() { return name; }
        public void setName(String name) { this.name = name; }
        public Double getPrice() { return price; }
        public void setPrice(Double price) { this.price = price; }
    }

    // 1. GET (ID) - Trả về 200 OK hoặc 404 Not Found
    @GetMapping("/{id}")
    public ResponseEntity<Item> getItemById(@PathVariable Long id) {
        return items.stream()
                .filter(item -> item.getId().equals(id))
                .findFirst()
                .map(item -> new ResponseEntity<>(item, HttpStatus.OK))
                .orElse(new ResponseEntity<>(HttpStatus.NOT_FOUND)); // Chuẩn 404
    }

    // 2. POST - Tạo mới, trả về 201 Created
    @PostMapping
    public ResponseEntity<Item> createItem(@RequestBody Item item) {
        item.setId(nextId.getAndIncrement());
        items.add(item);
        return new ResponseEntity<>(item, HttpStatus.CREATED); // Chuẩn 201
    }

    // 3. PUT - Cập nhật, trả về 200 OK hoặc 404 Not Found
    @PutMapping("/{id}")
    public ResponseEntity<Item> updateItem(@PathVariable Long id, @RequestBody Item itemDetails) {
        Optional<Item> existingItem = items.stream()
                .filter(item -> item.getId().equals(id))
                .findFirst();

        if (existingItem.isPresent()) {
            Item itemToUpdate = existingItem.get();
            itemToUpdate.setName(itemDetails.getName());
            itemToUpdate.setPrice(itemDetails.getPrice());
            return new ResponseEntity<>(itemToUpdate, HttpStatus.OK); // Chuẩn 200
        } else {
            return new ResponseEntity<>(HttpStatus.NOT_FOUND); // Chuẩn 404
        }
    }

    // 4. DELETE - Xóa, trả về 204 No Content hoặc 404 Not Found
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteItem(@PathVariable Long id) {
        boolean removed = items.removeIf(item -> item.getId().equals(id));
        if (removed) {
            return new ResponseEntity<>(HttpStatus.NO_CONTENT); // Chuẩn 204
        } else {
            return new ResponseEntity<>(HttpStatus.NOT_FOUND); // Chuẩn 404
        }
    }
}