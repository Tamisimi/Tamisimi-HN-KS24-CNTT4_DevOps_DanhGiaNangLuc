# ===== Giai đoạn build =====
FROM gradle:8.10-jdk17 AS build
WORKDIR /app
COPY . .
RUN gradle bootJar --no-daemon

# ===== Giai đoạn chạy =====
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Tạo user thường tên shop
RUN addgroup -S shop && adduser -S shop -G shop

# Copy file jar từ giai đoạn build
COPY --from=build /app/build/libs/shoplite.jar app.jar

# Chuyển sang user shop
USER shop

# Phiên bản ứng dụng (mặc định dev, truyền qua build-arg khi release)
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
