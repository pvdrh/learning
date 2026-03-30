# Lộ trình học Helm — 10 ngày

---

## Ngày 1: Giới thiệu Helm và Kubernetes

### Lý thuyết
- **Giới thiệu Kubernetes:** Cấu trúc, thành phần, lợi ích và các khái niệm quan trọng (Pods, Services, Deployments, StatefulSets)
- **Giới thiệu Helm:** Tại sao cần Helm? Helm là gì? Các thành phần của Helm (Charts, Repos, Releases)
- **Cài đặt Helm:** Hướng dẫn chi tiết cách cài đặt Helm trên các môi trường khác nhau (macOS, Windows, Linux)
- **Khám phá Helm Chart:** Cấu trúc thư mục, các file quan trọng (`Chart.yaml`, `values.yaml`, `templates/`)
- **Tìm hiểu về Repos:** Các Helm Repos phổ biến (ArtifactHub, Bitnami), cách thêm và quản lý Repos

### Bài tập thực hành
- [ ] Tạo một Helm Chart đơn giản để triển khai một Pod NGINX
- [ ] Tìm và cài đặt một Helm Chart từ ArtifactHub hoặc Bitnami (ví dụ: MySQL, WordPress)
- [ ] Tạo một Helm Repo cục bộ và thêm Helm Chart của bạn vào đó

---

## Ngày 2: Làm việc với Helm Charts và Repos

### Lý thuyết
- **Tìm hiểu chuyên sâu về `values.yaml`:** Các kiểu dữ liệu, cấu trúc phân cấp, cách ghi đè giá trị
- **Cài đặt Helm Chart từ Repos:** Tìm kiếm và cài đặt Helm Chart từ các Repos công cộng
- **Quản lý vòng đời Helm Chart:** Nâng cấp, rollback, gỡ bỏ Helm Chart
- **Helm Hooks:** Sử dụng Hooks để thực hiện các tác vụ trước/sau khi cài đặt, nâng cấp, gỡ bỏ

### Bài tập thực hành
- [ ] Tùy chỉnh Helm Chart NGINX (ngày 1) bằng cách thay đổi `values.yaml` (số replicas, image tag)
- [ ] Nâng cấp Helm Chart NGINX lên phiên bản mới hơn
- [ ] Sử dụng Helm Hook để tạo một ConfigMap trước khi cài đặt Helm Chart NGINX

---

## Ngày 3: Helm Templates và Templating Nâng cao

### Lý thuyết
- **Giới thiệu về Helm Templating:** Tại sao cần templating? Công cụ templating của Helm (Go template)
- **Thực hành cơ bản:** Tạo các template đơn giản để sinh ra Kubernetes manifests
- **Các hàm và toán tử:** `quote`, `toYaml`, `toJson`, `default`, `ternary`, v.v.
- **Helm template nâng cao:**
  - `range` — lặp qua các giá trị
  - `with` — thay đổi phạm vi (scope)
  - `define` và `template` — tạo các template con

### Bài tập thực hành
- [ ] Tạo template sinh ra Deployment với số replicas lấy từ `values.yaml`
- [ ] Tạo template sinh ra Service với các port lấy từ `values.yaml`
- [ ] Tạo template phức tạp sinh ra Ingress với các rules lấy từ `values.yaml`

---

## Ngày 4: Quản lý phụ thuộc và cấu trúc Helm Chart phức tạp

### Lý thuyết
- **Quản lý phụ thuộc:**
  - Khai báo và quản lý các phụ thuộc trong `Chart.yaml`
  - Truyền giá trị giữa các Helm Chart
  - Quản lý các phiên bản phụ thuộc
- **Cấu trúc Helm Chart phức tạp:**
  - Chia nhỏ Helm Chart thành nhiều subchart
  - Tạo thư viện template dùng chung
  - Sử dụng conditional template để tùy chỉnh cho các môi trường khác nhau

### Bài tập thực hành
- [ ] Tạo Helm Chart để triển khai WordPress, dùng MySQL làm subchart
- [ ] Tạo thư viện template dùng chung để định nghĩa cấu trúc của một Deployment
- [ ] Dùng conditional template để tùy chỉnh Helm Chart WordPress cho môi trường production và development

---

## Ngày 5: Xây dựng Helm Chart tùy chỉnh

### Lý thuyết
- **Quy trình xây dựng Helm Chart:**
  - Thiết kế cấu trúc Helm Chart
  - Viết các template Kubernetes manifests
  - Kiểm thử và gỡ lỗi
- **Các công cụ hỗ trợ:**
  - `helm lint` — kiểm tra chất lượng Helm Chart
  - `helm template` — xem trước Kubernetes manifests
- **Tích hợp Helm Chart với CI/CD pipeline**

### Bài tập thực hành
- [ ] Xây dựng Helm Chart cho một ứng dụng web đơn giản (Node.js hoặc Python)
- [ ] Viết các unit test cho Helm Chart
- [ ] Tích hợp Helm Chart vào một CI/CD pipeline (Jenkins, GitLab CI)

---

## Ngày 6: Helm Plugin

### Lý thuyết
- **Giới thiệu về Helm Plugin:** Khái niệm, lợi ích, cách thức hoạt động
- **Các Helm Plugin phổ biến:**
  - `helm diff` — so sánh sự khác biệt giữa các phiên bản Helm Chart
  - `helm secrets` — quản lý bí mật trong Helm Chart
  - `helm push` — đẩy Helm Chart lên Helm Repo
- **Xây dựng Helm Plugin tùy chỉnh:**
  - Cấu trúc của một Helm Plugin
  - Viết code bằng Go
  - Đóng gói và phân phối Helm Plugin

---

## Ngày 7: Helm Operator

### Lý thuyết
- **Giới thiệu về Helm Operator:** Khái niệm, lợi ích, kiến trúc
- **Cài đặt và cấu hình:**
  - Dùng Helm để cài đặt Helm Operator
  - Tạo Custom Resource Definitions (CRDs)
  - Cấu hình Helm Operator để quản lý Helm Chart
- **Sử dụng Helm Operator:**
  - Tạo HelmRelease CRD để triển khai Helm Chart
  - Quản lý vòng đời Helm Chart bằng Helm Operator
  - Tích hợp với Prometheus, Grafana

---

## Ngày 8: Helm Chart Testing

### Lý thuyết
- **Tại sao cần kiểm thử Helm Chart?** Các loại kiểm thử Helm Chart
- **Công cụ kiểm thử:**
  - `helm unittest` — viết các unit test cho Helm Chart
  - `Kubetest` — kiểm thử Helm Chart trên Kubernetes cluster
  - `Terratest` — kiểm thử Helm Chart bằng Terraform

### Bài tập thực hành
- [ ] Viết và thực thi các bài kiểm tra cho Helm Chart

---

## Ngày 9: Helm Chart Best Practices

### Thiết kế cấu trúc
- Chia nhỏ Helm Chart thành nhiều subchart
- Sử dụng các thư viện template dùng chung
- Dùng conditional template để tùy chỉnh cho các môi trường khác nhau

### Viết template
- Sử dụng các hàm và toán tử Helm template hiệu quả
- Tránh các lỗi thường gặp khi viết template
- Tối ưu hóa template để tăng hiệu suất

### Quản lý phụ thuộc
- Sử dụng các phiên bản phụ thuộc cụ thể
- Kiểm tra tính tương thích giữa các phụ thuộc
- Cập nhật phụ thuộc thường xuyên

---

## Ngày 10: Helm Chart Security

### Lý thuyết
- **Các vấn đề bảo mật:**
  - Lỗ hổng trong template Helm Chart
  - Lỗ hổng trong các phụ thuộc Helm Chart
  - Quản lý bí mật không an toàn
- **Công cụ và kỹ thuật bảo mật:**
  - `Snyk` — quét Helm Chart để tìm lỗ hổng bảo mật
  - `Trivy` — quét Helm Chart tìm lỗ hổng và vấn đề cấu hình
  - `helm secrets` — quản lý bí mật một cách an toàn

### Bài tập thực hành
- [ ] Áp dụng các biện pháp bảo mật cho Helm Chart

---

## Tài liệu tham khảo

- [Helm trong 10 ngày — Yến Trinh](https://yentrinh.hashnode.dev/helm-trong-10-ngay)