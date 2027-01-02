# AWS Cloud Practitioner

AWS Cloud Practitioner 溫習筆記：雲端概念、核心服務、安全、定價與架構。

> 範圍註記：價格、免費層、服務名稱與認證細節會變，時效性內容以最新 AWS 文件及官方考試指南為準。最後覆核：
> 2027-01-02。

## 雲端運算基礎

NIST 五特徵：on-demand self-service、broad network access、resource pooling、rapid elasticity、measured service。

| 模式        | 說明                                           |
| ----------- | ---------------------------------------------- |
| **Private** | 專屬單一組織                                   |
| **Public**  | 供應商共享基礎設施（AWS、Azure、Google Cloud） |
| **Hybrid**  | 私有與公有環境相連的組合                       |

| 模式     | 說明                           | 例子              |
| -------- | ------------------------------ | ----------------- |
| **IaaS** | 租用運算、儲存、網絡等基礎設施 | EC2               |
| **PaaS** | 管理應用程式，不用管底層平台   | Elastic Beanstalk |
| **SaaS** | 直接使用完成的應用程式         | Gmail             |

商業效益：CAPEX 轉 OPEX、規模經濟、不用猜容量、提升速度與敏捷度、快速拓展全球、專注應用而非數據中心維運。

責任共擔：**AWS** 負責雲端*本身*的安全（設施、硬件、託管基礎設施、AWS 營運的服務）；**客戶**負責雲端*內*的安全
（資料、身分權限、設定、訪客系統修補、加密選擇）；意識培訓、設定管理、修補管理按服務模式**共用**。

## 全球基礎設施

| 概念                       | 說明                                    |
| -------------------------- | --------------------------------------- |
| **Region**                 | 含多個 Availability Zone 的地理區域     |
| **Availability Zone (AZ)** | Region 內互相隔離的數據中心群           |
| **Edge location / PoP**    | CloudFront、Route 53 等使用的邊緣節點   |
| **Local Zone**             | 靠近使用者的 Region 延伸                |
| **Wavelength**             | 電信 5G 網絡邊緣的基礎設施              |
| **Outposts**               | 放在客戶設施的 AWS 硬件，供混合工作負載 |

選 Region 考慮：合規、延遲、可用服務、成本。全球服務：IAM、Route 53、CloudFront、WAF；Region 範圍：EC2、VPC、
RDS、DynamoDB。

## IAM 與身分

- **Root user**：全部權限；啟用 MFA，只在必要時用。
- **IAM user**：長期身分，可設主控台密碼或 access key。
- **IAM group**：使用者集合，不可包含 group。
- **IAM role**：臨時憑證身分；AWS 服務、跨帳戶、聯邦使用者首選。
- **Policy**：定義資源允許／拒絕動作的 JSON；**Least privilege**：只授予必要權限。
- **STS** 簽發臨時憑證；**IAM Identity Center** 提供跨帳戶與應用程式的 SSO；**Cognito** 管理應用使用者身分。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowDescribeLoadBalancers",
      "Effect": "Allow",
      "Action": ["elasticloadbalancing:Describe*"],
      "Resource": "*"
    }
  ]
}
```

要點：policy 語言版本 `2012-10-17`；身分型 policy 通常省略 `Principal`，資源型 policy 才有 `Principal`；JSON 不支援
註解；明示 `Deny` 覆寫 `Allow`。

存取：Management Console、AWS CLI、AWS SDK、CloudShell。CLI/SDK 用 access key 或臨時憑證，優先 role 而非長期 key。

## 運算

### EC2

- 可設定 CPU、記憶體、儲存、網絡與 security group 的虛擬伺服器。
- 機型：general purpose、compute optimized、memory optimized、storage optimized、accelerated computing。
- 可用 user data 啟動時 bootstrap。
- **Security group**：實例層虛擬防火牆；stateful；預設只允許指定入站，允許全部出站。
- 連線：SSH（macOS/Linux/Windows 10+）、EC2 Instance Connect、Session Manager（可不開 SSH port）。

| 定價選項                               | 重點                   |
| -------------------------------------- | ---------------------- |
| **On-Demand**                          | 按時／秒付費，無承諾   |
| **Reserved Instances / Savings Plans** | 承諾 1 或 3 年，較便宜 |
| **Spot Instances**                     | 閒置容量折扣，可被中斷 |
| **Dedicated Hosts / Instances**        | 實體隔離               |
| **Capacity Reservations**              | 在指定 AZ 預留容量     |

容器與無伺服器：**ECS** 執行容器（可用 EC2）；**Fargate** 無伺服器容器，免管 EC2；**ECR** 容器映像 registry；
**EKS** 受管 Kubernetes；**Lambda** 事件觸發的無伺服器函式；**Batch** 受管批次；**Lightsail** 簡化運算；
**Elastic Beanstalk** PaaS 部署；**Auto Scaling + ELB** 擴縮與分流（ALB 為 Layer 7，NLB 為 Layer 4）。

## 儲存

EBS：區塊儲存卷，掛載至同一 AZ 的 EC2；可建 snapshot 備份並跨 Region 複製。**EC2 Instance Store**：暫存、實體掛載
，實例停止或主機故障即遺失資料。

S3：物件儲存，bucket 名稱全球唯一，物件以 key 儲存；單一物件上限 5 TB，大於 5 GB 必須 multipart upload。存取控制：
Block Public Access、bucket policy、IAM policy、舊 ACL。Versioning 防誤刪與回滾；複寫分 CRR 與 SRR；提供伺服器端
與用戶端加密；Transfer Acceleration 經 edge location 加速上載。類別：S3 Standard、Standard-IA、One Zone-IA、
Intelligent-Tiering、Glacier 系列、Express One Zone。

檔案與混合：**EFS** Linux 受管共享檔案儲存，跨 EC2 與 AZ 掛載；**FSx** 受管檔案系統（Windows File Server、Lustre
、NetApp、OpenZFS）；**Storage Gateway** 提供 file／volume／tape gateway；**Snow family** 離線遷移與邊緣運算裝置。

## 資料庫

- **RDS**：受管關聯式資料庫，自動修補、備份、failover；Multi-AZ 為高可用，read replica 為讀取擴展。
- **Aurora** 兼容 MySQL/PostgreSQL，有 serverless；**DynamoDB** 無伺服器 NoSQL，DAX 快取，Global Tables 跨 Region。
- **Redshift** 欄式資料倉儲（OLAP）；**ElastiCache** 受管 Redis/Memcached；**DocumentDB** 兼容 MongoDB。
- **Neptune** 圖形；**Timestream** 時序；**Athena** 以 SQL 查 S3；**Glue** 無伺服器 ETL 與資料目錄。
- **EMR** 受管 Hadoop/Spark；**DMS** 資料庫遷移（同質／異質）；**QuickSight** 商業智能儀表板。

## 網絡

### VPC

- Region 內邏輯隔離網絡，子網分佈各 AZ；公有子網通往 Internet Gateway，私有子網經 NAT Gateway／NAT instance 出外網。
- **Security group** stateful、實例層；**NACL** stateless、子網層，支援 allow 與 deny。
- **VPC Flow Logs** 擷取 IP 流量資訊；**VPC peering** 連接兩個 VPC，不具傳遞性。
- **VPC endpoint** 私有存取 AWS 服務：gateway endpoint 支援 S3、DynamoDB，interface endpoint 支援其餘多數服務。
- **AWS PrivateLink** 跨 VPC／帳戶私有連線；**Site-to-Site VPN** 公網加密連線；**Direct Connect** 專用私有實體連線；
  **Transit Gateway** 連接多個 VPC 與在地網絡。

### 邊緣與 DNS

- **Route 53** 受管 DNS；路由政策：simple、weighted、latency、failover、geolocation、multivalue。
- **CloudFront** CDN，在 edge location 快取，S3 origin 用 Origin Access Control；**Global Accelerator** 經 edge
  location 路由 TCP/UDP，不快取；**S3 Transfer Acceleration** 加速 S3 上／下載。
- **WAF** Layer 7 防火牆，保護 CloudFront、ALB、API Gateway、AppSync；**Shield** DDoS 防護，Standard 內置，
  Advanced 加强防護與支援。

## 整合與管理

- **SQS** 訊息佇列解耦；**SNS** 發布／訂閱；**EventBridge** 事件匯流排；**Kinesis** 即時串流；**Amazon MQ** 支援
  AMQP、MQTT 等協定的受管 broker；**Step Functions** 無伺服器工作流程編排。
- **CloudFormation** 範本化 IaC；**CDK** 以程式語言定義並產生 CloudFormation；**Systems Manager** 管理 EC2 與在地系統
  （含 Session Manager、Parameter Store）。
- **CloudWatch** 指標、日誌、警報、儀表板；**CloudTrail** API 活動稽核日誌；**AWS Config** 追蹤資源設定與合規；
  **Trusted Advisor** 成本、安全、效能、限額建議；**AWS Health Dashboard** 服務健康與帳戶事件。
- **AWS Organizations** 集中帳戶、合併帳單、SCP；**Control Tower** 建立與治理多帳戶環境；**RAM** 跨帳戶共享資源。

## 安全與合規

- **GuardDuty** 以日誌與 ML 偵測威脅；**Inspector** 工作負載與容器映像漏洞評估；**Macie** 發現分類 S3 敏感資料（PII）。
- **Security Hub** 跨帳戶集中安全發現；**Detective** 調查安全發現與活動；**Network Firewall** 保護 VPC 流量的防火牆；
  **Firewall Manager** 跨帳戶集中管理防火牆規則。
- **KMS** 受管加密金鑰（客戶管理／AWS 管理金鑰）；**CloudHSM** 專用硬件安全模組；**ACM** 申請管理 SSL/TLS 憑證；
  **Secrets Manager** 儲存與輪替密鑰；**Artifact** 取得合規報告與協議。

測試前查最新 AWS 滲透測試政策；未授權測試不允許。

## AI 與應用服務

- **Rekognition** 影像／影片分析；**Transcribe** 語音轉文字；**Polly** 文字轉語音；**Translate** 翻譯；**Comprehend**
  自然語言處理；**Lex** 對話介面／聊天機械人；**Textract** 文件文字與資料抽取。
- **Kendra** 企業智能搜尋；**Personalize** 即時推薦；**SageMaker** 建立、訓練、部署 ML 模型；**Bedrock** 受管基礎模型。
- **AppSync** 受管 GraphQL 與即時同步；**Amplify** 應用開發平台；**IoT Core** 連接 IoT 裝置；
  **WorkSpaces / AppStream 2.0** 虛擬桌面與應用串流。

## 定價、帳單與支援

原則：按用量付費；預留容量或承諾用量減價；用量越大越平（規模經濟）。成本驅動：運算時間、儲存量、出站資料傳輸。
AWS Pricing Calculator 在部署前估算。

- **Billing dashboard** 帳戶成本摘要；**Cost Explorer** 分析與視覺化支出；**AWS Budgets** 門檻警示與動作。
- **Cost and Usage Reports** 詳細帳單；**Cost Allocation Tags**：`aws:` 為 AWS 產生，`user:` 為使用者自訂。
- **Savings Plans** 靈活承諾，選前與 Reserved Instances 比較；**Consolidated Billing** 合併帳戶帳單與用量折扣。

免費層與 credit 有期限且會變，以 AWS 最新條款為準。支援計劃回應時間與功能各異，查現行文件；Trusted Advisor 與
Support Center 為常見考點。

## Well-Architected 與雲端採用

- **六大支柱**：Operational Excellence、Security、Reliability、Performance Efficiency、Cost Optimization、Sustainability。
- **CAF 六觀點**：Business、People、Governance、Platform、Security、Operations。
- **CAF 四範疇**：Technology、Process、Organization、Product。

## 快速比較

| 對比                                 | 關鍵差異                                                    |
| ------------------------------------ | ----------------------------------------------------------- |
| **Security group vs NACL**           | stateful vs stateless；實例 vs 子網；只 allow vs allow/deny |
| **RDS Multi-AZ vs read replica**     | failover／高可用 vs 讀取擴展                                |
| **CloudFront vs Global Accelerator** | 快取／CDN vs TCP/UDP 加速（不快取）                         |
| **S3 vs EBS vs EFS**                 | 物件 vs 區塊 vs 共享檔案儲存                                |
| **IAM user vs role**                 | 長期身分 vs 臨時憑證                                        |
| **SQS vs SNS vs EventBridge**        | 佇列 vs 發布訂閱 vs 事件匯流排                              |
