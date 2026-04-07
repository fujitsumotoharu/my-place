sequenceDiagram
participant A as 管理者
participant Admin as Angular Admin
participant API as Go API
participant DB as PostgreSQL
participant S3 as S3
participant U as 一般ユーザー
participant Web as Next Web

    A->>Admin: 記事作成/編集
    Admin->>API: 保存リクエスト
    API->>DB: 記事データ保存
    API-->>Admin: 保存結果

    A->>Admin: 画像アップロード
    Admin->>API: アップロード要求
    API->>S3: 画像保存
    API-->>Admin: 画像URL返却

    U->>Web: 公開ページアクセス
    Web->>API: 公開記事取得
    API->>DB: 公開記事を取得
    API-->>Web: 記事データ返却
    Web-->>U: コンテンツ表示
