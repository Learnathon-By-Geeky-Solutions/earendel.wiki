Here's the updated **Technology Stack** section, now including **Grafana**, **Prometheus**, **RabbitMQ**, and additional **badges** for missing technologies.  

---

# 🛠 Technology Stack  

## 🚀 Core Framework & Runtime  

[![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=.net&logoColor=white)](https://dotnet.microsoft.com/download)  
Latest **LTS** version with:  
✔ **Native AOT compilation** for faster execution  
✔ **Built-in container support** for efficient deployment  
✔ **Improved async performance** and lower memory footprint  
✔ **Enhanced dependency injection** for modularity  

[![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-8-purple?style=for-the-badge&logo=.net&logoColor=white)](https://dotnet.microsoft.com/apps/aspnet)  
✔ **Minimal APIs** for better performance  
✔ **Built-in rate limiting & OpenAPI integration**  
✔ **Advanced middleware pipeline & routing**  

---

## ☁️ Cloud & Infrastructure  

[![Azure](https://img.shields.io/badge/Azure-Cloud-blue?style=for-the-badge&logo=microsoft-azure&logoColor=white)](https://azure.microsoft.com/)  
✔ **Azure App Service** – Primary hosting platform  
✔ **Azure Application Insights** – Real-time monitoring & diagnostics  

[![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)  
✔ **Multi-stage builds** for optimized images  
✔ **Development & production-ready configurations**  

---

## 🛢 Data Storage & Caching  

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)  
✔ **Advanced indexing** for performance  
✔ **JSON support** for flexible storage  
✔ **Full-text search** capabilities  
✔ **Partitioning for scalability**  

[![Redis](https://img.shields.io/badge/Redis-Caching-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)  
✔ **Distributed caching** for faster access  
✔ **Session management** & real-time data handling  
✔ **Rate limiting implementation**  

---

## 🔧 Modern Development Tools  

### **.NET Aspire (Preview)**
✔ **Cloud-native development stack**  
✔ **Distributed application support**  
✔ **Service discovery, health checks, telemetry, and resilience patterns**  

### **API Development**  
✔ **Carter** – Minimal API organization  
✔ **API Versioning** – Using `Asp.Versioning.Http` v8.1.0  
✔ **Swagger/OpenAPI** – API documentation with authentication & schema support  

### **Authentication & Security**  
✔ **JWT Authentication** – Token-based security  
✔ **ASP.NET Core Identity** – User management  
✔ **RBAC (Role-Based Access Control)**  
✔ **Multi-Tenant Security** – Using `Finbuckle.MultiTenant` v9.0.0  

---

## 📂 Data Access & ORM  

[![Entity Framework Core](https://img.shields.io/badge/Entity_Framework_Core-8.0-512BD4?style=for-the-badge&logo=.net&logoColor=white)](https://docs.microsoft.com/en-us/ef/core/)  
✔ **Advanced query capabilities**  
✔ **Compiled queries for better performance**  
✔ **Bulk operations support**  

✔ **Ardalis.Specification** – Implements the Specification Pattern  

---

## 🏗 Architecture Implementation  

### **CQRS Implementation**  
[![MediatR](https://img.shields.io/badge/MediatR-CQRS-red?style=for-the-badge)](https://github.com/jbogard/MediatR)  
✔ **Command/Query Separation**  
✔ **Notification handling** for event-driven workflows  

### **Domain-Driven Design**  
✔ **Domain Events**  
✔ **Aggregate Roots**  
✔ **Value Objects**  
✔ **Domain Services**  

---

## 🏗 Background Processing  

[![Hangfire](https://img.shields.io/badge/Hangfire-Job_Scheduling-2D9CDB?style=for-the-badge)](https://www.hangfire.io/)  
✔ **Recurring tasks & job scheduling**  
✔ **Background job monitoring**  

### **Messaging & Events**  

[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Message_Broker-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)  
✔ **Event-driven architecture**  
✔ **Message queuing & Pub/Sub pattern**  

---

## 📊 Logging & Monitoring  

[![Serilog](https://img.shields.io/badge/Serilog-Logging-4E9BCD?style=for-the-badge)](https://serilog.net/)  
✔ **Console, file, Elasticsearch, OpenTelemetry, and Seq integration**  

[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Tracing-orange?style=for-the-badge)](https://opentelemetry.io/)  
✔ **Distributed tracing & metrics collection**  

[![Grafana](https://img.shields.io/badge/Grafana-Monitoring-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)  
✔ **Real-time visualization of metrics**  
✔ **Interactive dashboards for system performance tracking**  

[![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-DC382D?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)  
✔ **Powerful monitoring and alerting system**  
✔ **Time-series database for metric collection**  

---

## 🛠 Development & Testing  

✔ **FluentValidation** – Request & business rule validation  
✔ **Mapster** – High-performance object mapping  

### **Email Services**  
✔ **MimeKit** – Email composition and templates  

---

## ⚙️ DevOps & CI/CD  

[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI/CD-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)  
✔ **Automated builds & deployments**  
✔ **Continuous integration & testing**  

[![SonarCloud](https://img.shields.io/badge/SonarCloud-Code_Quality-F3702A?style=for-the-badge&logo=sonarcloud&logoColor=white)](https://sonarcloud.io/)  
✔ **Code quality analysis & security scanning**  

---

## 💻 Development Environment  

✔ **Visual Studio 2022**  
✔ **JetBrains Rider**  
✔ **VS Code**  
✔ **Docker Desktop**  

---

## 📖 Project Management & Documentation  

✔ **Azure DevOps** – Task tracking  
✔ **Swagger/OpenAPI** – API documentation  
✔ **GitHub Wiki** – Technical documentation  

---

## 📦 Key NuGet Packages  

```plaintext
Infrastructure Dependencies:
- Ardalis.Specification.EntityFrameworkCore v8.0.0
- Asp.Versioning.Http v8.1.0
- Carter v8.2.1
- Finbuckle.MultiTenant v9.0.0
- Hangfire v1.8.18
- MediatR v12.4.1
- Serilog (various sinks) v6.0.0+

Core Dependencies:
- FluentValidation v11.11.0
- Mapster v7.4.0
- MimeKit v4.11.0
```

 