# [ClinicCare Pro: Hệ thống quản lý phòng khám trên AWS]

## Quản lý hiệu quả – An toàn & Bảo mật – Tách Frontend/Backend

---

# Executive Summary

ClinicCare Pro là nền tảng quản lý phòng khám toàn diện, bao gồm **Web Admin (Next.js)**, **User App (React Native)** và **Doctor App (React Native)**, chạy trên hạ tầng AWS Free Tier.

- **Problem statement**: Quy trình đặt lịch, quản lý bệnh nhân, bác sĩ và hồ sơ y tế còn phân tán, thiếu tự động – dẫn đến tốn thời gian, dễ sai sót.
- **Solution overview**:
  - **Frontend**: Next.js cho Admin, React Native cho Bệnh nhân và Bác sĩ
  - **Backend**: NestJS trên AWS (API Gateway, Lambda/ECS, RDS/DynamoDB, S3, SNS)
- **Business benefits & ROI**:
  - Giảm 50% thời gian xử lý lịch hẹn và quản lý hồ sơ
  - Giảm 30% chi phí vận hành giấy tờ
  - Hoàn vốn trong **9 tháng**
- **Investment & Timeline**: Khoảng **200 triệu VNĐ**, triển khai trong **10 tuần**.
- **Success metrics**:
  - 5.000 tài khoản active (bệnh nhân/bác sĩ) sau 6 tháng
  - 90% lịch hẹn thành công (no-show <10%)
  - Uptime ≥ 99,9%

# 1. Problem Statement

## 1.1 Current Situation

- Bệnh nhân gọi điện hoặc web cũ để đặt lịch, dễ trùng lịch và quên hủy.
- Admin phải duyệt thủ công, quản lý Excel nhiều sheet.
- Bác sĩ không có app riêng để xem lịch và hồ sơ, mất thời gian tra cứu.

## 1.2 Key Challenges

- **Thiếu tự động hóa**: Đặt lịch → duyệt → nhắc lịch còn thủ công.
- **Dữ liệu phân tán**: Hồ sơ, kết quả xét nghiệm, đơn thuốc không đồng bộ.
- **Tương tác kém**: Bệnh nhân/Bác sĩ không có thông báo đẩy/SMS chính xác.

## 1.3 Stakeholder Impact

| Stakeholder      | Pain Points                                      |
| ---------------- | ------------------------------------------------ |
| Bệnh nhân        | Khó đặt/hủy lịch, thiếu nhắc hẹn                 |
| Admin phòng khám | Duyệt thủ công, dễ sót lịch, mất nhiều thời gian |
| Bác sĩ           | Không nắm được lịch, hồ sơ rời rạc               |

## 1.4 Business Consequences

- Giảm trải nghiệm bệnh nhân, uy tín phòng khám suy giảm.
- Tăng chi phí hành chính, nhân sự.
- Dễ sai sót hồ sơ y tế, ảnh hưởng chất lượng khám chữa.

# 2. Solution Architecture

## 2.1 Architecture Overview

React Native (User/Doctor Apps)  
 ↕ HTTPS  
API Gateway ──> Lambda/ECS (NestJS)  
 ↳ Amazon RDS (PostgreSQL) hoặc DynamoDB  
 ↳ Amazon S3 (Hồ sơ, ảnh, phiếu khám)  
 ↳ Amazon SNS (Push/SMS)  
Next.js (Web Admin) ── HTTPS ──> API Gateway

## 2.2 AWS Services Used & Justification

| Service        | Vai trò                                     | Lý do chọn                         |
| -------------- | ------------------------------------------- | ---------------------------------- |
| API Gateway    | Quản lý & định tuyến API                    | Thống nhất, dễ triển khai bảo mật  |
| Lambda/ECS     | Chạy NestJS backend                         | Linh hoạt, autoscale với free tier |
| RDS / DynamoDB | Lưu dữ liệu bệnh nhân, lịch hẹn, hồ sơ      | RDS: quan hệ; DynamoDB: on-demand  |
| S3             | Lưu file ảnh, kết quả xét nghiệm, đơn thuốc | 5 GB miễn phí, bền bỉ              |
| SNS            | Gửi push notification & SMS                 | 1 M publish miễn phí               |
| CloudWatch     | Giám sát logs & metrics                     | Miễn phí cơ bản                    |

## 2.3 Component Interactions & Data Flow

1. **Đặt lịch**: App gửi request đến API Gateway → Lambda/ECS → ghi RDS/DynamoDB → SNS gửi nhắc hẹn
2. **Quản lý hồ sơ**: Admin upload file qua Next.js → API → S3 lưu trữ → trả URL
3. **Doctor App**: Lấy lịch khám và hồ sơ từ API, hiển thị offline-support

## 2.4 Security & Compliance

- IAM Role phân quyền chặt chẽ
- Mã hóa-at-rest cho RDS/DynamoDB & S3
- HTTPS/TLS 1.2+ bắt buộc
- Tuân thủ **HIPAA** (nếu mở rộng quốc tế)

## 2.5 Scalability & Performance

- Lambda/ECS autoscale theo load
- RDS Multi-AZ hoặc DynamoDB on-demand
- CloudFront (tương lai) cache static từ S3

## 2.6 Integration Points

- Webhook nhắc lịch qua Zalo/SMS provider

# 3. Technical Implementation

## 3.1 Implementation Phases

| Phase | Deliverables                                 |
| ----- | -------------------------------------------- |
| P1    | Module Auth, User, Patient, Doctor (Backend) |
| P2    | Web Admin: Quản lý user & lịch hẹn           |
| P3    | RN User App: Đặt lịch, xem kết quả khám      |
| P4    | RN Doctor App: Xem lịch, hồ sơ, ghi kết quả  |
| P5    | Notification & Upload integration            |
| P6    | Reporting & Analytics (Admin)                |
| P7    | Testing (Unit/Integration/Load)              |
| P8    | Security Review & Performance Tuning         |
| P9    | Deployment & Handover                        |

## 3.2 Technical Requirements

- **Compute**: Lambda 512 MB hoặc ECS t2.micro
- **Database**: RDS PostgreSQL 20 GB / DynamoDB 25 GB
- **Storage**: S3 ~2 GB
- **Network**: VPC private subnets cho database

## 3.3 Development Approach

- **Git flow**: feature → develop → release → main
- **CI/CD**: GitHub Actions + CloudFormation/CDK
- **Code Quality**: ESLint, Prettier, Coverage ≥ 80%

## 3.4 Testing Strategy

- **Unit tests**: Jest (Backend/Frontend)
- **Integration**: Postman/Newman
- **Load test**: Artillery (500 concurrent users)
- **Security scan**: Snyk, OWASP ZAP

## 3.5 Deployment Plan

- Dev → Test → Prod
- **Blue/Green deployment** cho ECS/Lambda
- Rollback tự động khi health check fail

# 4. Timeline & Milestones

| Tuần | Công việc chính                        | Milestone                       |
| ---- | -------------------------------------- | ------------------------------- |
| 1    | Backend: User, Patient, Doctor modules | API CRUD cơ bản                 |
| 2    | Web Admin: Quản lý user & booking      | Admin UI hoàn thiện             |
| 3    | RN User App: Auth, Booking screen      | User App beta                   |
| 4    | RN Doctor App: Lịch khám & hồ sơ       | Doctor App beta                 |
| 5    | Notification & Upload (S3 + SNS)       | Nhắc lịch & lưu file hoàn chỉnh |
| 6    | Reporting & Analytics trên Admin       | Dashboard báo cáo               |
| 7    | Testing toàn diện & Security Review    | Test pass & audit               |
| 8    | Deploy Prod & Handover                 | Go-live & tài liệu bàn giao     |

# 5. Budget Estimation

## 5.1 Infrastructure Costs (AWS, hàng tháng)

| Dịch vụ        | Định mức miễn phí  | Dự kiến tiêu thụ | Chi phí     |
| -------------- | ------------------ | ---------------- | ----------- |
| Lambda/ECS     | 1M req / 750h free | 400K req / 100h  | 0 USD       |
| API Gateway    | 1M calls / tháng   | 300K calls       | 0 USD       |
| RDS / DynamoDB | 25 GB, 200M req    | 10 GB, 50M req   | 0 USD       |
| S3             | 5 GB storage       | 2 GB             | 0 USD       |
| SNS            | 1M publish         | 50K SMS/Push     | ~10 USD     |
| **Tổng**       |                    |                  | **~10 USD** |

## 5.2 Development Costs (one-time)

- 1 dev × 10 tuần × 40 h/tuần × 30 USD/h ≈ **12 000 USD**

## 5.3 Operational Costs (hàng năm)

- AWS over-free usage & support: **~2 000 USD**
- Maintenance & DevOps: **5 000 USD**

## 5.4 ROI Analysis

- **Chi phí 1 năm**: ~19 000 USD
- **Lợi ích dự kiến**:
  - Giảm chi phí hành chính: 12 000 USD/năm
  - Tăng doanh thu (dịch vụ khám online): 15 000 USD/năm
- **Break-even**: trong 8–9 tháng

# 6. Risk Assessment

| Rủi ro                        | Xác suất   | Ảnh hưởng  | Ưu tiên | Giải pháp giảm thiểu               |
| ----------------------------- | ---------- | ---------- | ------- | ---------------------------------- |
| AWS outage                    | Thấp       | Cao        | Cao     | Multi-AZ, fallback Lambda/ECS      |
| Dữ liệu nhạy cảm (bảo mật)    | Trung bình | Cao        | Cao     | Pen-test, mã hóa, IAM chặt chẽ     |
| Người dùng không chấp nhận UI | Trung bình | Trung bình | Trung   | Thu thập feedback, iterate UX      |
| Request vượt free tier        | Cao        | Trung bình | Cao     | Giám sát CloudWatch, autoscale     |
| Yếu tố pháp lý (HIPAA/GDPR)   | Thấp       | Trung bình | Trung   | Tư vấn pháp lý, chính sách rõ ràng |

# 7. Expected Outcomes

- **Technical Metrics**:
  - Uptime ≥ 99,9%
  - API latency < 200 ms
  - Test coverage ≥ 80%
- **Business Benefits**:
  - 5.000 users active sau 6 tháng
  - Giảm 30% chi phí hành chính
  - Tăng 40% lượt khám online
- **Short-term (0–6 tháng)**: MVP hoàn thiện, thu thập feedback
- **Long-term (>18 tháng)**: AI hỗ trợ chẩn đoán, multi-region deployment