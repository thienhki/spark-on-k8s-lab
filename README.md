# Apache Spark on Kubernetes - Lộ trình thực hành 4 tuần

Kho lưu trữ tài liệu, cấu hình YAML và mã nguồn thực hành triển khai **Apache Spark trên Kubernetes** theo kiến trúc thực tế: **Kubeflow Spark Operator + S3/MinIO + Apache Iceberg + Python K8s Client**.

## Môi trường thực hành (Ubuntu)
- **OS:** Ubuntu Linux
- **Cluster:** Kind (Kubernetes in Docker)
- **Storage:** MinIO (S3-compatible) + Apache Iceberg REST Catalog
- **Orchestration:** Kubeflow Spark Operator (`v1beta2`) & Kubernetes Python Client

---

## Tiến độ học tập (4 Tuần)

### Tuần 1: Nền tảng K8s cốt lõi & Spark Native (`week1-native-spark/`)
- [ ] **Ngày 1–2:** Cài đặt Docker Engine, `kubectl`, `kind`, `helm` trên Ubuntu; cấu hình `inotify` và tạo cụm `kind`.
- [ ] **Ngày 1–2:** Tạo namespace `data-platform` và cấu hình RBAC (`ServiceAccount`, `Role`, `RoleBinding`) cho Spark Driver.
- [ ] **Ngày 3–4:** Build Docker image `spark-runtime:3.5` kèm thư viện `hadoop-aws` và nạp vào cụm bằng `kind load docker-image`.
- [ ] **Ngày 3–4:** Cài đặt MinIO qua Helm và tạo bucket `lakehouse`.
- [ ] **Ngày 5–7:** Chạy thành công job PySpark đọc/ghi dữ liệu trên MinIO bằng `spark-submit --master k8s://... --deploy-mode cluster`.
- [ ] **Ngày 5–7:** Thực hành kiểm tra bộ nhớ (`memory` + `memoryOverhead`) và xử lý lỗi `OOMKilled`.

### Tuần 2: Làm chủ Kubeflow Spark Operator (`week2-spark-operator/`)
- [ ] **Ngày 8–9:** Cài đặt Kubeflow Spark Operator bằng Helm Chart và chạy thử mẫu `spark-pi.yaml`.
- [ ] **Ngày 10–12:** Viết manifest `SparkApplication` (`sparkoperator.k8s.io/v1beta2`) chạy job đọc/ghi MinIO.
- [ ] **Ngày 10–12:** Cấu hình `restartPolicy: Never`, `timeToLiveSeconds` và gắn `emptyDir` làm scratch volume (không đặt `spark.local.dir`).
- [ ] **Ngày 13–14:** Cấu hình Dynamic Allocation trên K8s với `spark.dynamicAllocation.shuffleTracking.enabled=true`.

### Tuần 3: Tối ưu kiến trúc Production (`week3-lakehouse-decoupled/`)
- [ ] **Ngày 15–17:** Tách biệt Runtime Image và Code Image; cấu hình `initContainers` (`spark-code-sync`) chép code vào `emptyDir`.
- [ ] **Ngày 18–19:** Tạo `ConfigMap` chứa cấu hình kết nối và mount vào `/app/config` của Driver và Executor.
- [ ] **Ngày 20–21:** Cài đặt Iceberg REST Catalog lên cụm `kind` và cấu hình `sparkConf` (`spark.sql.catalog.*`, `NO_PROXY`).
- [ ] **Ngày 20–21:** Chạy job PySpark tạo bảng, chèn và truy vấn dữ liệu Apache Iceberg trên MinIO.

### Tuần 4: Tự động hóa với Python K8s Client & Helm (`week4-python-orchestrator/`)
- [ ] **Ngày 22–24:** Viết class `SparkApplicationBuilder` & `Dispatcher` bằng thư viện `kubernetes` Python Client (`create_namespaced_custom_object`).
- [ ] **Ngày 25–26:** Xây dựng vòng lặp Monitor polling trạng thái CRD (`COMPLETED`, `FAILED`, `SUBMISSION_FAILED`) và lưu kết quả vào DB.
- [ ] **Ngày 27–28:** Thực hành gắn nhãn node (`kubectl label nodes`) và định tuyến Executor bằng `nodeSelector` / `tolerations`.
- [ ] **Ngày 27–28:** Đóng gói ứng dụng điều phối thành Helm Chart và cài đặt Spark History Server để xem Spark UI.

---

## Các câu lệnh gỡ lỗi thường dùng
```bash
# Kiểm tra trạng thái SparkApplication CRD
kubectl get sparkapplications -n data-platform
kubectl describe sparkapplication <ten-app> -n data-platform

# Kiểm tra trạng thái và log của Driver/Executor pods
kubectl get pods -n data-platform
kubectl logs <ten-driver-pod> -n data-platform