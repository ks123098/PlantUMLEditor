# PlantUML Layout Kontrol Rehberi

## Sol-Sağ Yerleşim Nasıl Yapılır?

### 1. Left to Right Direction
En basit yöntem - tüm diyagramı soldan sağa döndürür:

```plantuml
@startuml
left to right direction

actor User
usecase "Do Something" as UC1
User --> UC1
@enduml
```

### 2. Together Gruplaması
İlişkili elemanları gruplar:

```plantuml
@startuml
left to right direction

together {
    actor User1
    actor User2
}

together {
    usecase UC1
    usecase UC2
}

User1 --> UC1
User2 --> UC2
@enduml
```

### 3. Hidden Links (Gizli Bağlantılar)
Elemanları zorla yerleştirir:

```plantuml
@startuml
actor User
usecase UC1
actor Admin

' Gizli bağlantı - sadece layout için
User -[hidden]right- UC1
UC1 -[hidden]right- Admin

' Gerçek ilişkiler
User --> UC1
Admin --> UC1
@enduml
```

### 4. Manuel Pozisyonlama
Satır satır kontrol:

```plantuml
@startuml
left to right direction

' Sol sütun
actor User1
actor User2

' Merkez
usecase UC1
usecase UC2

' Sağ sütun  
actor Admin1
actor Admin2

User1 --> UC1
User2 --> UC2
UC1 <-- Admin1
UC2 <-- Admin2
@enduml
```

## İpuçları

### Ok Yönleri
- `-->` : Soldan sağa
- `<--` : Sağdan sola
- `<-->` : İki yönlü
- `-up->` : Yukarı
- `-down->` : Aşağı
- `-left->` : Sola
- `-right->` : Sağa

### Layout Komutları
- `left to right direction` : Yatay düzen
- `top to bottom direction` : Dikey düzen (default)

### Stil için
```plantuml
skinparam linetype ortho  ' Dik açılı çizgiler
skinparam linetype polyline  ' Esnek çizgiler
```

## Örnek: İki Taraflı Use Case

```plantuml
@startuml
left to right direction

' Sol taraf - Kullanıcılar
actor User1
actor User2

' Merkez - Sistem
rectangle System {
    usecase UC1
    usecase UC2
}

' Sağ taraf - Admin
actor Admin

' İlişkiler
User1 --> UC1
User2 --> UC2
UC1 <-- Admin
UC2 <-- Admin
@enduml
```

## Editörde Nasıl Kullanılır?

1. Template'lerden **"RobotSystemUseCase"** seç
2. Veya kendi kodunu yaz, başına `left to right direction` ekle
3. Compile et
4. Sol-sağ düzen göreceksin!
