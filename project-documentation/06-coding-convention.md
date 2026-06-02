# 1. Quy ước đặt tên (Naming Conventions)

- Đặt tên POM: Đặt tên theo dạng PascalCase và kết thúc bằng chữ Page.Ví dụ: LoginPage.ts, DashboardPage.ts.

- Test case: Đặt tên dạng kebab-case và bắt buộc phải có đuôi .spec.ts.Ví dụ: auth-login.spec.ts, product-checkout.spec.ts.

- Tên biến và hàm: Sử dụng camelCase. Tên hàm nên bắt đầu bằng một động từ hành động.Ví dụ: loginButton, loginToSystem.

- Hằng số sử dụng UPPER_CASE.Ví dụ: TIMEOUT_SHORT

# 2. Áp dụng POM (page object model)

- Không lưu trực tiếp locator và action trong test case. Cấu hình tập trung trong các file POM
- Ưu tiên sử dụng playwright locator. Hạn chế sử dụng xpath locator hoặc X-path locator

# 3. Tổ chức testcase

- Chức năng lớn gom nhóm thành test.describe
- Các test case gồm nhiều test step
- Tận dụng Hooks (test.beforeEach, test.afterEach) và cài đặt môi trường ban đầu (global setup) giúp code ngắn gọn
