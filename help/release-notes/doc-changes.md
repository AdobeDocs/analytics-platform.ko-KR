---
title: Customer Journey Analytics 설명서 업데이트
description: 2019년 12월 이후 Customer Journey Analytics 설명서 세트의 콘텐츠 업데이트를 나열합니다.
exl-id: 1cfb9810-e083-4a68-9c58-295e674da8d7
solution: Customer Journey Analytics
feature: Release Notes
autotag-review: '2026-05-19T11:00:09.733Z'
TQID: 'https://experienceleague.adobe.com/hHcvSYqGtYuKbPLvtu2qALBNLA0cogWxEUYxu-ktUvM'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b743a5d9-dc51-41ed-8b2f-86a1f8de430f
    internal-label: Analytics dashboards
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
  - id: e634a07b-b7ca-4af3-a124-3024ce559e17
    internal-label: Workspace panels
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
  - id: eb00932f-4d46-46bc-b1d8-10de7588db8d
    internal-label: Data governance
subfeature_v2:
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: e182afd27c3541b9cf06170e75d63b6b3082c724
workflow-type: tm+mt
source-wordcount: '7581'
ht-degree: 90%
---

# Customer Journey Analytics - 설명서 업데이트

Customer Journey Analytics 문서가 시작된 이후로 다음과 같이 업데이트되었습니다.

## 2026

| 기능 | 설명 |
|---|---|
| **2026년 12월** | |
| B2B 사용자가 계정 결합을 위한 보호 기능 | 계정당 보고 가능한 행 및 B2B 사용자에 대한 [보호 기능](/help/technotes/guardrails.md)을 추가하여 전환 확인 기간 및 재생 빈도를 계산했습니다. 또한 중복 행을 제거하고 데이터 보기 가드레일의 이름을 명확히 했습니다. |
| 연도별 연결당 행에 대한 보호 기능 | 일부 데이터 센터에 대해 더 높은 제한으로 연도별 연결당 행에 대한 [보호 기능](/help/technotes/guardrails.md#data-transfer-limits)을 업데이트했습니다. |
| **2026년 11월** | |
| Customer Journey Analytics으로 업그레이드할 때 Coworker 사용 | 업그레이드 단계 생성 및 데이터 유효성 검사와 같은 새로운 Adobe CX Enterprise Coworker 기능에 대한 링크가 포함된 [Adobe Analytics에서 Customer Journey Analytics으로 업그레이드](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md)가 업데이트되었습니다. |
| 지표 중복 제거 범위 | [지표의 중복 제거 범위가 Person](/help/data-views/component-settings/metric-deduplication.md)(으)로 설정되어 전체 달력으로 지표가 평가되는 경우 적용되는 주의 사항이 제거되었습니다. 중복 제거 범위가 개인으로 설정된 지표의 경우 이제 중복 제거가 선택한 보고 기간 내에만 적용됩니다. |
| **2026년 10월** | |
| 데이터 보기 보호 기능 | 조직의 최대 데이터 보기 수(2,000 ~ 5,000)에 대해 [guadrail](/help/technotes/guardrails.md)을(를) 업데이트했습니다. |
| 웹 데이터를 사용하여 유료 미디어 데이터 가입 | [사용 사례 안내서](/help/use-cases/cross-channel/paid-media-web.md) 유료 미디어 데이터를 웹 데이터와 결합하는 방법. |
| 시각화에 대한 선택 잠금 | 구성된 데이터 원본 설정과 선택 항목을 잠그지 않도록 [데이터 원본 관리](/help/analysis-workspace/visualizations/t-sync-visualization.md)를 재구성했습니다. 또한 시각화가 자유 형식 테이블의 행에 잠겨 있을 때 [선택 잠금](/help/analysis-workspace/visualizations/t-sync-visualization.md#lock-selection)이 작동하는 방식을 명확히 설명했습니다. 잠긴 분류 행이 더 이상 테이블에 없을 때 수행되는 작업도 포함됩니다. |
| 세그먼트 연산자에 대한 대소문자 구분 | [표준 연산자](/help/components/segments/seg-operators.md#standard-operators)를 사용하는 경우 결과는 대소문자를 구분하지 않습니다. 단, **[!UICONTROL 일치]**&#x200B;와(과) **[!UICONTROL 불일치]**&#x200B;는 예외입니다. |
| 표 열의 키보드 탐색 | 화면 판독기 피드백을 포함하여 키보드를 사용하여 Analysis Workspace에서 테이블 열을 [크기 조정](/help/analysis-workspace/workspace-faq/aw-accessibility.md#resize-columns) 및 [다시 정렬](/help/analysis-workspace/workspace-faq/aw-accessibility.md#rearrange-columns)하는 방법을 문서화했습니다. 또한 [테이블 열 작업](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#table-column-actions) 섹션이 핫키에 추가되었습니다. |
| AI Assistant 및 Data Insights Agent이 Coworker로 대체됨 | AI Assistant 및 Data Insights Agent 문서를 제거했습니다. Adobe CX Enterprise Coworker은 두 기능을 모두 대체합니다. 자세한 내용은 [동료 채팅으로 데이터 분석](https://experienceleague.adobe.com/ko/docs/coworker/content/chat/use-cases/data-insights/analytics-overview)을 참조하세요. 또한 변경 내용을 반영하도록 [Customer Journey Analytics 기능 지원](/help/getting-started/aa-vs-cja/cja-aa.md#cja-not-aa)을 업데이트했습니다. |
| Content Analytics 유료 미디어 채널 | 유료 미디어 소스 커넥터(예: Google 광고 또는 Meta 광고)를 사용하고 Content Analytics 유료 미디어 채널을 구성 및 활성화하여 데이터 세트 및 데이터 보기 구성 요소의 자동 구성에 대한 포괄적인 [설명서](/help/content-analytics/config/paid-media.md). |
| 대화 인사이트 | 대화 통찰력에 대한 [설명서](/help/conversation-insights/overview.md). |
| Brand Visibility | 자세한 정보로 [브랜드 가시성 인바운드 통합](/help/integrations/bv/bv.md#inbound-integration)에 대한 설명서를 업데이트했습니다. |
| **2026년 9월** | |
| 화살표 및 폴아웃에 대한 여정 캔버스 비교 | [여정 캔버스 시각화 구성](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings)에서 &#39;[!UICONTROL 비교 대상]&#39; 설정을 업데이트하여 날짜 범위 간 비율 변경이 이제 여정의 각 노드, 화살표 및 폴아웃에 표시됨을 표시합니다. |
| 블로그 게시물 통합 | 다음과 같은 블로그 게시물을 통합했습니다.<ul><li>[Adobe CJA에서 &#39;값 없음&#39;을 처리하기 위한 전체 플레이북](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/the-complete-playbook-for-handling-no-value-in-adobe-cja-12769?lang=ko#M598)</li><li>[Adobe Experience Platform 및 Customer Journey Analytics 데이터 이그레스 사용 사례 심층 분석](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/adobe-experience-platform-customer-journey-analytics-data-egress-use-cases-deep-dive-12725?lang=ko)</li></ul>[데이터 내보내기](/help/use-cases/data-export/overview.md) 사용 사례와 새로운 [값 없음](/help/use-cases/data-views/no-value.md) 사용 사례 문서에서. |
| 새 크기 조정 바로 가기 작업 | 이제 Analysis Workspace의 새 키보드 단축키를 사용하여 [패널 또는 시각화 크기 조정](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#resize-panel-or-visualization)을 더 넓게, 더 좁게, 더 높이 또는 더 짧게 수행할 수 있습니다. |
| **2026년 8월** | |
| 대상자 새로 고침에 대한 명확한 정보 | [대상 게시](/help/components/audiences/publish.md#audience-builder)할 때 새로 고침을 예약할 수 있는 대상 수는 Customer Journey Analytics 권한에 따라 다르며 75개에서 150개 사이임을 명확히 했습니다. |
| **2026년 7월** | |
| Brand Visibility | [브랜드 가시성 인바운드 통합](/help/integrations/bv/bv.md#inbound-integration)에 대한 설명서. |
| 사용 인터페이스 | 연결을 위한 [사용 인터페이스](/help/connections/manage-connections.md#usage) 설명서에 대한 업데이트입니다. |
| 하위 이벤트 분석 | [하위 이벤트 분석](/help/components/segments/sub-event.md) 및 [사용자 지정 컨테이너](/help/data-views/create-dataview.md#custom-containers)에 대한 설명서입니다. |
| 인라인 분류 | [인라인 분류](/help/analysis-workspace/visualizations/freeform-table/column-row-settings/table-settings.md#inline-classifications)에 대한 설명서입니다. |
| **2026년 6월** | |
| 새로운 GA4 안내서 | [Google Analytics 4에서 Customer Journey Analytics으로 전환](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/compare-aa-cja/ga-to-cja/home)이 추가되었습니다. |
| **2026년 5월** | |
| Content Analytics용 JavaScript 라이브러리 | Experience Platform 데이터 수집 태그 없이 [Content Analytics Javascript 라이브러리](/help/content-analytics/config/tags-agnostic.md)를 사용하여 웹 채널용 Content Analytics을 구현하는 방법에 대한 설명서입니다. |
| Data Mirror 고려 사항 | [Data Mirror 데이터 세트](/help/data-mirror/data-mirror.md)를 설정할 때 고려해야 하는 요소를 설명하는 [설명서](/help/data-mirror/considerations.md)입니다. |
| Content Analytics 모바일 채널 | Content Analytics 모바일 채널의 기능 및 구성을 설명하는 [Content Analytics 설명서](/help/content-analytics/content-analytics.md) 업데이트입니다. |
| **2026년 4월** | |
| 파생 필드 지침 | 파생 필드 작업에 대한 [지침](/help/use-cases/data-views/derived-fields/guidelines.md)(모범 사례, 가드레일 및 일반적인 위험)이 포함된 문서를 추가했습니다. |
| Journey Optimizer 통합 시 포함할 수 있는 두 데이터 세트에 대한 누락된 설명서가 추가되었습니다. | IMS 조직에 대해 높은 처리량 트랜잭션 메시지 추가 기능을 사용하도록 설정하면 [프로필이 아닌 시스템 생성 데이터 세트 두 개가 추가로](/help/integrations/ajo.md#high-throughput-add-on-datasets) 연결에 포함됩니다. |
| 코호트 분석 사용 사례 업데이트 | 피드백을 기반으로 집단 분석 사용 사례에 Analysis Workspace 사례를 추가했습니다. |
| **2026년 3월** | |
| 패널 분류 | 새로운 [분류](/help/analysis-workspace/c-panels/panels.md#break-down-a-panel) 기능을 지원하도록 [패널의 드롭 영역](/help/analysis-workspace/c-panels/panels.md#drop-zone)에 대한 설명서를 재구성했습니다. |
| 잘못된 ID에 대한 기술 정보(BAVID) | [잘못된 ID에 대한 새 기술 정보](/help/technotes/badids.md)입니다. 이 기술 정보는 잘못된 ID의 정의, Customer Journey Analytics 인터페이스에서 잘못된 ID가 사용되는 위치 그리고 연결에서 데이터를 조사하여 잘못된 ID를 찾아내는 방법에 대해 설명합니다. |
| 연결에서 데이터 세트 미리보기 다시 디자인 | 결합을 사용할 수 있는 데이터 세트에 대한 추가 [미리 보기 정보 결합](/help/stitching/use-stitching-ui.md#datasets-preview)에 대한 설명서를 포함하여 개인 기반 연결에서 데이터 세트를 [추가](/help/connections/create-connection.md#add-datasets) 또는 [편집](/help/connections/create-connection.md#edit-a-dataset)할 때 개선된 데이터 미리 보기 환경에 대한 설명서를 업데이트했습니다. |
| Content Analytics 썸네일 및 미리 보기 | Content Analytics에서 추가 시각화를 위한 [썸네일](/help/content-analytics/report/report.md#thumbnails) 및 [미리 보기](/help/content-analytics/report/report.md#previews)에 대한 설명서입니다. |
| **2026년 2월** | |
| 헤더 재정의 | Content Analytics에 대한 추가 [헤더 재정의 구성](/help/content-analytics/config/guided.md#header-overrides)에 대한 설명서입니다. |
| 계산된 지표 가드레일 | [조직에 대해 계산된 최대 지표 수에 대한 가드레일](/help/technotes/guardrails.md#segments-and-calculated-metrics)이 업데이트되었습니다. 최대 지표 수는 이제 50,000개입니다. |
| 독립 실행형 Content Analytics | [Content Analytics의 독립 실행형 구성](/help/content-analytics/config/standalone.md)에 대한 설명서를 추가했습니다. |
| **2026년 1월** | |
| 스키마 설계 | [Customer Journey Analytics에 사용할 스키마를 설계](/help/getting-started/cja-upgrade/cja-upgrade-schema-architect.md)하는 데 필요한 중요한 정보와 컨텍스트를 추가했습니다. |


## 2025

| 기능 | 설명 |
| --- | --- |
| **2025년 12월** | |
| 샌드박스 변경의 의미 | 샌드박스 삭제 또는 재설정이 미치는 영향을 [삭제 및 재설정 의미](/help/technotes/deletion.md) 문서에 추가했습니다. |
| **2025년 11월** | |
| 연결당 일일 행 수에 대한 가드레일 | 연결당 하루 최대 평균 행 수에 대한 [데이터 전송 제한 가드레일 정보](/help/technotes/guardrails.md)가 추가되었습니다. |
| **2025년 10월** | |
| Data Insights 에이전트에 대한 액세스 관리 | [데이터 보기를 활성화하기 위한 권한 요구 사항과 프로세스](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2c-overview/data-analysis-ai)가 업데이트되었습니다. |
| 기여도 구성 | 모델, 컨테이너 및 전환 확인 기간에 대한 새 기여도 구성 옵션을 반영하도록 추가 업데이트 |
| Experience Platform 대상자 수집 및 활용 | [Experience Platform 대상자 수집 및 사용](/help/use-cases/data-ingestion/ingest-aep-segments.md) 방법에 대한 사용 사례 문서를 업데이트했습니다. |
| Customer Journey Analytics로 업그레이드할 조직 준비하기 | [Customer Journey Analytics로 업그레이드할 조직을 준비하는 방법](/help/getting-started/cja-upgrade/cja-upgrade-org-readiness.md)에 대한 정보가 추가되었습니다. |
| LLM 및 AI 생성 트래픽에 대한 보고서 | 파생 필드를 기반으로 LLM 및 AI 생성 트래픽을 보고하는 방법에 대한 [사용 사례 문서](/help/use-cases/data-views/derived-fields/ai-traffic.md)가 추가되었습니다. 이 문서는 [Adobe Customer Journey Analytics의 LLM 및 AI 생성 트래픽 추적 및 분석](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/tracking-and-analyzing-llm-and-ai-generated-traffic-in-adobe/ba-p/771967?profile.language=ko) 블로그 문서를 기반으로 합니다. |
| **2025년 9월** | |
| 1900년 이전 날짜 | Customer Journey Analytics에서 1900년 이전 날짜를 처리하는 방법에 대한 [참고 사항](/help/connections/create-connection.md#datasets)을 추가했습니다. |
| 실시간 보고 | Customer Journey Analytics에 [실시간 보고](/help/components/real-time/real-time.md)에 대한 설명서를 추가했습니다. |
| 사용 인터페이스 | 업데이트된 Connections의 [사용 인터페이스](/help/connections/manage-connections.md#usage)에 대한 설명서를 추가했습니다. |
| Journey Optimizer 데이터 세트 연결 | 결합에 사용할 수 있는 [자동 생성된 Journey Optimizer 데이터 세트 목록](/help/stitching/overview.md#journey-optimizer-datasets)이 문서화되었습니다. |
| 컨텍스트 레이블 | 데이터 보기 구성 요소에서 [컨텍스트 레이블](/help/data-views/component-settings/overview.md#context-labels)의 사용 및 목적에 대한 배경 정보를 더 추가했습니다. |
| **2025년 8월** | |
| Adobe Advertising과의 새로운 통합 | [Adobe Advertising과의 통합](/help/integrations/advertising.md)에 대한 정보가 추가되었습니다. |
| 새로운 파생 필드 함수 | 새로운 파생 필드 함수에 대한 설명서: [날짜 계산](/help/data-views/derived-fields/derived-fields.md#date-math), [깊이](/help/data-views/derived-fields/derived-fields.md#depth) 및 [타입캐스트](/help/data-views/derived-fields/derived-fields.md#typecast) |
| **2025년 7월** | |
| 디버거 | Analysis Workspace에서 프로젝트 디버거를 활성화, 사용 및 비활성화하는 방법에 대한 새 문서입니다. |
| 흐름 시각화 성능 권장 사항 | 단일 흐름 시각화에서 10개 이상의 노드를 확장해 두면 보고 시간에 영향을 줄 수 있다는 정보가 추가되었습니다. |
| 키에 Adobe Azure 앱 액세스 권한을 부여하는 대체 방법 | Azure에서 Customer Journey Analytics용 [고객 관리형 키를 설정](/help/privacy/cmk.md#set-up-customer-managed-keys-for-customer-journey-analytics-on-azure)할 때 권한 부여 동의를 통해 권한을 부여하는 방법에 대한 정보를 추가했습니다. |
| **2025년 6월** | |
| 새로운 단축키 액션 | 이제 Analysis Workspace의 새로운 키보드 단축키를 사용하여 프로젝트에서 [작업 영역 패널을 위아래로 이동](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#move-panel-actions)할 수 있습니다. |
| **2025년 5월** | |
| Customer Journey Analytics [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} | 다음을 포함하여 곧 출시될 Customer Journey Analytics B2B Edition에 대한 초안 설명서: <ul><li>새로운 [개요](/help/getting-started/cja-b2b-edition.md), [개념 및 기능](/help/getting-started/cja-b2b-concepts-features.md), [빠른 시작 안내서](/help/getting-started/cja-b2b-quick-start-guide.md), [전환 안내서](/help/getting-started/cja-b2b-transition.md), [사용 사례](/help/use-cases/b2b/b2b-edition/use-cases-overview.md) 문서</li><li>기존 설명서에 대한 다수의 업데이트</li></ul>Customer Journey B2B Edition 설명서, 문서 및 기능은 [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} 배지로 레이블이 지정됩니다. |
| 결합 검증 | 인증 성공률과 전반적인 개인 식별 성능에 식별 스티칭이 어떻게 영향을 미치는지 [검증](/help/stitching/validate.md)하기 위한 설명서가 추가되었습니다. |
| 이벤트 심도 차원 | 데이터 보기의 [표준 차원](/help/components/dimensions/overview.md#standard-dimensions)의 일부로 포함된 새로운 이벤트 심도 차원에 대한 설명서입니다. |
| **2025년 4월** | |
| 전체 테이블 내보내기 한도 증가 | 고객이 전체 테이블 내보내기에 사용할 수 있는 [열 수](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-workspace/export/export-cloud#comparison-of-full-table-export-in-customer-journey-analytics-to-data-warehouse-in-adobe-analytics)가 5개 차원과 5개 지표에서 10개 차원과 10개 지표로 변경되었습니다. |
| 연결 | 곧 출시될 Customer Journey B2B Edition에 맞춰 Customer Journey Connections 설명서를 다시 작업하고 업데이트했습니다. |
| 제품 분석 사용 사례 | [Customer Journey Analytics에 제품 분석](/help/use-cases/product-analysis.md)이 추가되었습니다. |
| 공유된 지표 및 차원 | [공유 지표 및 차원](/help/data-views/shared-metrics-dimensions/smd-overview.md) 기능에 대한 설명서가 추가되었습니다. |
| Report Builder | [Report Builder](/help/report-builder/rb-overview.md) 설명서를 검토하고 업데이트했습니다. |
| 사용 조회 및 관리 | Customer Journey Analytics 사용을 [조회](/help/connections/manage-connections.md#usage) 및 [관리](/help/technotes/estimate-usage.md)하는 방법에 대한 설명서가 다시 작성되었습니다. |
| Adobe Content Analytics | [Content Analytics](/help/content-analytics/content-analytics.md)를 사용하면 대량의 콘텐츠 데이터를 쉽고 빠르게 조사하여 트렌드를 파악하고, 예외 항목을 발견하고, 콘텐츠 피로도를 식별하고, 콘텐츠 노출로부터 인사이트를 얻을 수 있습니다. |
| Adobe Experience Platform에 스트리밍 미디어 데이터를 수집하기 위한 업데이트된 XDM 필드 | 스트리밍 미디어 데이터를 Adobe Experience Platform으로 수집할 때, 스트리밍 미디어 매개변수 설명서의 “XDM 필드 경로” 제목 아래에 표시된 XDM 필드 경로는 더 이상 사용해서는 안 됩니다. 이러한 필드 경로는 다음 페이지에서 찾을 수 있으며 “더 이상 사용되지 않음”으로 표시됩니다. [오디오 및 비디오 매개변수](https://experienceleague.adobe.com/ko/docs/media-analytics/using/implementation/variables/audio-video-parameters), [광고 매개변수](https://experienceleague.adobe.com/ko/docs/media-analytics/using/implementation/variables/ad-parameters), [챕터 매개변수](https://experienceleague.adobe.com/ko/docs/media-analytics/using/implementation/variables/chapter-parameters), [플레이어 상태 매개변수](https://experienceleague.adobe.com/ko/docs/media-analytics/using/implementation/variables/player-state-parameters) 및 [품질 매개변수](https://experienceleague.adobe.com/ko/docs/media-analytics/using/implementation/variables/quality-parameters). |
| 미디어 컬렉션: 새로운 Media Reporting XDM을 위한 Adobe Source Connector 업데이트 | Analytics 소스 커넥터는 Adobe Analytics의 스트리밍 미디어 데이터를 Web SDK에서 사용하는 동일한 필드에 자동으로 매핑합니다. 이전에는 데이터가 이전 위치와 새 위치 모두에 매핑되어 있었지만 앞으로는 새 위치만 사용됩니다. [자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| 용어 변경: “필터”에서 “세그먼트”로 변경 | 이전에는 Adobe Customer Journey Analytics에서 세그먼트를 “필터”라고 불렀습니다. 이 용어는 이제 Adobe Analytics와 일치하게 되었습니다. 이제 “필터”는 “세그먼트”로 호칭합니다. (검색 필터는 여전히 &quot;필터&quot;라고 부릅니다.) UI와 설명서가 업데이트되었습니다. |
| **2025년 3월** | |
| Quantum Metric 사용 사례 | [Quantum Metric](/help/use-cases/third-party/quantum-metric/qm-overview.md)에서 데이터를 수집하기 위한 사용 사례가 추가되었습니다. |
| 제품 사용 템플릿 | 새로운 Workspace 템플릿을 사용하면 조직 내에서 Customer Journey Analytics 제품이 어떻게 사용되는지 확인할 수 있습니다. [자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-workspace/templates/use-templates) |
| Customer Journey Analytics 업그레이드 안내서 | Adobe Analytics에서 Customer Journey Analytics로 업그레이드하기 위한 단계별 안내서를 생성할 수 있습니다. 사용자 정의 안내서 생성을 시작하려면 [!DNL Customer Journey Analytics]에 로그인한 다음 **[!UICONTROL Workspace]** 탭에서 **[!UICONTROL Customer Journey Analytics로 업그레이드]**&#x200B;를 선택합니다. [자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/compare-aa-cja/upgrade-to-cja/cja-upgrade-recommendations#upgrade-process) |
| 숫자 차원의 “값 없음” 라인 항목 업데이트 | 숫자 차원의 경우 이 업데이트를 사용하면 세그먼트에서 “값 없음” 차원 항목을 사용하고 보고서에서 “값 없음” 라인 항목에 대한 분류를 수행할 수 있습니다. [자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-dataviews/component-settings/no-value-options#numeric) |
| 미디어 컬렉션: 새로운 Media Reporting XDM을 위한 Adobe Source Connector 업데이트 | Analytics 소스 커넥터는 Adobe Analytics의 스트리밍 미디어 데이터를 Web SDK에서 사용하는 동일한 필드에 자동으로 매핑합니다. 이전에는 데이터가 이전 위치와 새 위치 모두에 매핑되어 있었지만 앞으로는 새 위치만 사용됩니다. [자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| **2025년 2월** |  |
| 미디어 컬렉션: 새로운 Media Reporting XDM을 위한 Adobe Source Connector 업데이트 | Analytics 소스 커넥터는 [Adobe Analytics의 스트리밍 미디어 데이터](https://experienceleague.adobe.com/ko/docs/analytics/implementation/aep-edge/xdm-var-mapping?lang=en)를 Web SDK에서 사용하는 동일한 필드에 자동으로 매핑합니다. 이전에는 데이터가 이전 위치와 새 위치 모두에 매핑되어 있었지만 앞으로는 새 위치만 사용됩니다. |
| BI 확장 - 확장된 지원 | Customer Journey Analytics BI 확장 기능은 이제 [Looker, Jupyter Notebook 및 R Studio](/help/use-cases/data-views/bi-extension-usecases.md)를 지원합니다. |
| **2025년 1월** |  |
| 업데이트된 연결 사용 경험 | 이제 연결의 [사용](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-connections/manage-connections?lang=en#connections-usage) 탭에서 핵심 데이터, 수집 데이터 및 내역 데이터와 같은 보고 가능 행에 대한 개선된 시각화가 제공됩니다. 연결, 데이터 세트, 샌드박스 또는 태그별로 사용 데이터를 확인하고 분류할 수도 있습니다. |
| 사용량 지표 | 개선된 [사용 지표](/help/connections/manage-connections.md#usage) 인터페이스에 대한 설명서가 업데이트되었습니다. |
| 제품 사용 | [제품 사용](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/tools/product-usage/usage-overview)에서는 조직에서 Customer Journey Analytics를 어떻게 사용하는지 확인할 수 있습니다. |
| 가이드 분석 | 가이드 분석에서 [가이드 분석](/help/guided-analysis/overview.md)을 사용할 수 있도록 설명서를 업데이트했습니다. |
| Journey Optimizer의 보고서 페이지에서의 Customer Journey Analytics의 사용자 정의 템플릿 사용에 대한 설명서 | 이제 [Customer Journey Analytics에서 템플릿을 만들거나 편집](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-workspace/templates/create-templates?lang=en)한 다음 Journey Optimizer의 보고서 페이지에서 사용할 템플릿을 저장함으로써 Adobe Journey Optimizer에서 새 보고 인터페이스를 사용자 정의할 수 있습니다. 이전에는 Adobe Journey Optimizer에서 새 보고 인터페이스를 사용자 정의할 수 없었습니다. |
| Analysis Workspace의 템플릿 | 이제 Customer Journey Analytics에서 [미리 작성된 템플릿](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-workspace/templates/use-templates) 및 [회사 템플릿](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-workspace/templates/create-templates)을 사용할 수 있습니다. |
| 인텔리전트 캡션 v2 | 이제 [인텔리전트 캡션](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-workspace/visualizations/intelligent-captions?lang=en)이 여러 줄, 막대, 가로 막대, 도넛, 영역, 흐름 및 폴아웃 시각화에 대해 지원됩니다. 확장된 보기에서 모든 인텔리전트 캡션을 한 번에 표시하도록 선택할 수 있으며, 개별 인텔리전트 캡션을 하나씩 표시하도록 선택할 수도 있습니다. |

## 2024

| 기능 | 설명 |
| --- | --- |
| **2024년 11월** | |
| BI 확장 기능 사용 사례 | Power BI Desktop 및 Tableau Desktop과 같은 BI 도구에 대한 여러 [BI 확장 기능 사용 사례](/help/use-cases/data-views/bi-extension-usecases.md)에 대한 설명서입니다. |
| 스티칭 및 개인정보 보호 요청 | 개인정보 보호 요청의 결과로 발생하는 [향후 언스티칭 프로세스 변경 사항](/help/stitching/faq.md#frequently-asked-questions)에 대한 공지가 추가되었습니다. |
| **2024년 10월** | |
| 여정 캔버스 시각화 | [여정 캔버스](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-workspace/visualizations/journey-canvas/journey-canvas?lang=en)는 사람들이 정의된 여정을 어떻게 진행하거나 이탈하는지 분석할 수 있는 Analysis Workspace의 시각화입니다. |
| 자산 이전 | 다른 사용자에게 프로젝트, 세그먼트, 계산된 지표와 같은 구성 요소의 [소유권을 이전](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/tools/asset-transfer/transfer-assets)하여 연속성과 적절한 액세스 권한을 보장할 수 있습니다. |
| 개선된 사용 인터페이스 | 인터페이스 개선 사항을 반영하여 [모든 연결에서 수집된 행 및 보고 가능한 행의 사용량](/help/connections/manage-connections.md#usage)을 확인할 수 있도록 문서를 업데이트했습니다. |
| 공유 디바이스 | 스티칭을 사용하여 공유 디바이스의 데이터를 처리하고 완화하는 방법과 쿼리 서비스를 사용하여 데이터에서 공유 디바이스 노출을 파악하는 방법을 설명하는 [사용 사례 문서](/help/use-cases/stitching/shared-devices.md)가 추가되었습니다. |
| Analysis Workspace 성능의 요청 요소에 대한 새로운 정보 | [Analysis Workspace 성능 최적화](/help/technotes/optimizing-performance.md) 문서의 새로운 [요청 요소](/help/technotes/optimizing-performance.md#request-factors) 섹션에서는 요청이 처리되는 방식과 처리 시간에 영향을 미치는 다양한 요소에 대해 설명합니다. |
| Workspace 및 구성 요소 | Analysis Workspace 프로젝트(프로젝트, 시각화 및 패널) 및 구성 요소(주석, 차원, (계산된) 지표, 세그먼트, 날짜 범위, 알림, 예약된 프로젝트 및 대상자)에 대한 설명서를 새로 고쳤습니다. |
| 가이드 분석 | Analysis Workspace에서 [가이드 분석](/help/guided-analysis/overview.md)을 사용할 수 있도록 설명서를 업데이트했습니다. |
| 대상자 설명서 업데이트 | Analysis Workspace 내의 시각화에서 [대상자를 만들](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-components/audiences/publish?lang=en) 때 이제 패널 세그먼트와 열 세그먼트가 추가 기준으로 포함됩니다. |
| **2024년 9월** | |
| 요약 데이터 업데이트 | 요약 데이터 보고 시 [조회 데이터](/help/data-views/summary-data.md#lookup-data)를 올바르게 사용하는 방법에 대한 요약 데이터 문서를 업데이트했습니다. |
| BI 확장 기능 업데이트 | BI 확장 기능 설명서에 [기본값 및 제한 사항](/help/data-views/bi-extension.md#defaults-and-limitations) 섹션이 추가되었습니다. |
| 경고 | 이제 Customer Journey Analytics에서 사용할 수 있는 [경고](/help/components/c-intelligent-alerts/intelligent-alerts.md) 기능에 대한 설명서가 추가되었습니다. |
| 계산된 지표 관리자 및 세그먼트 관리자 내 “다음에서 사용” 열의 추가 정보 | [계산된 지표 관리자](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager?lang=en) 및 [세그먼트 관리자](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-components/cja-filters/manage-filters?lang=en)의 “다음에서 사용” 열에는 Report Builder 및 애드혹 구성 요소와 같은 새로운 보고 영역이 포함됩니다. |
| **2024년 8월** | |
| B2B 프로젝트 예시 | [B2B 조회 기능을 위한 새로운 변환 데이터 세트](/help/connections/transform-datasets-b2b-lookups.md)를 사용하여 Customer Journey Analytics에서 프로필(개인) 수준 B2B 데이터를 설정, 구성 및 보고하는 방법을 문서화한 [사용 사례](/help/use-cases/b2b/example.md)를 추가했습니다. |
| 업데이트된 데이터 내보내기 사용 사례 | 전환 확인 기간을 사용하여 세션 간에 속성을 올바르게 적용하는 방법을 설명하는 [쿼리 서비스(Data Distiller) 및 내보내기 데이터 세트](/help/use-cases/data-export/queryservice-export-datasets.md)에 더 자세한 쿼리 예시를 추가했습니다. |
| 요약 데이터 | [요약 데이터](/help/data-views/summary-data.md), [요약 데이터 그룹 구성 요소 설정](/help/data-views/component-settings/summary-data-group.md) 및 [요약 데이터 사용 사례](/help/use-cases/data-views/summary-data.md)에 대한 설명서를 추가했습니다. |
| **2024년 7월** | |
| 빠른 계산된 지표에 대해 추가된 정보 | [계산된 지표 빌더에서 생성된 계산된 지표](/help/components/apply-create-metrics.md#create-calculated-metrics-for-all-projects)와 [단일 프로젝트 내에서 빠른 계산된 지표로 생성된 지표](/help/components/apply-create-metrics.md#create-calculated-metrics-for-a-single-project) 간의 차이점을 명확히 설명하기 위해 [지표](/help/components/apply-create-metrics.md)에 대한 정보가 업데이트되었습니다. 또한 빠른 계산된 지표를 만드는 방법에 대한 자세한 내용을 추가했습니다.<p>계산된 지표 빌더에서 생성된 계산된 지표는 구성 요소 목록에서 사용할 수 있으며 조직 전체의 프로젝트에 적용할 수 있는 반면, 빠른 계산된 지표로 생성된 계산된 지표는 생성된 프로젝트 내에서만 사용할 수 있습니다.</p><p>또한 유사한 내용을 명확하게 하기 위해 [지표 빌드](/help/components/calc-metrics/cm-workflow/cm-build-metrics.md)에 대한 정보가 업데이트되었습니다.</p> |
| 파생 필드 중복 제거 함수 | 파생 필드 [중복 제거](/help/data-views/derived-fields/derived-fields.md#deduplicate) 함수에 대한 설명서를 추가했습니다. |
| 일반 오류 메시지 업데이트 | [일반 오류 메시지](/help/analysis-workspace/workspace-faq/error-messages.md)가 약간 업데이트되었습니다. |
| **2024년 6월** | |
| 스트리밍 미디어 기능을 참조하는 업데이트된 제품 이름 | 스트리밍 미디어 데이터를 수집하고 이를 Analysis Workspace에 표시하는 스트리밍 미디어 기능 세트를 참조할 때 “미디어 분석” 및 “스트리밍 미디어” 인스턴스가 “스트리밍 미디어 컬렉션 추가 기능” 및 “스트리밍 미디어 컬렉션”이라는 이름으로 대체되었습니다. <p>이번 업데이트는 Customer Journey Analytics 설명서와 [스트리밍 미디어 컬렉션 설명서](https://experienceleague.adobe.com/ko/docs/media-analytics/using/media-overview) 전체에 적용됩니다.</p> |
| 그래프 기반 결합 | 그래프 기반 스티칭을 도입하여 [결합 설명서](/help/stitching/overview.md)를 업데이트하고 재구성했습니다. |
| AI 어시스턴트 | Customer Journey Analytics을 위한 AI 어시스턴트에 대한 [설명서](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2c-overview/ai-assistant)를 추가했습니다. |
| B2B 조회를 위한 데이터 세트 변환 | B2B 조회 데이터 세트의 변환을 사용하여 [B2B 데이터(계정, 기회, 마케팅 목록 및 캠페인 포함)에서 개인 기반 조회](/help/connections//transform-datasets-b2b-lookups.md)를 지원하는 방법에 대한 설명서를 추가했습니다. |
| 파생 필드 함수 및 함수 템플릿 | 추가 파생 필드 함수([수학](/help/data-views/derived-fields/derived-fields.md#math), [다음 또는 이전](/help/data-views/derived-fields/derived-fields.md#next-or-previous), [요약](/help/data-views/derived-fields/derived-fields.md#summarize)) 및 [함수 템플릿](/help/data-views/derived-fields/derived-fields.md#function-templates)에 대한 설명서를 추가했습니다. |
| **2024년 5월** | |
| Target 통합 | [Adobe 통합 섹션](/help/integrations/at.md)에 Target과 Customer Journey Analytics을 통합하는 방법에 대한 문서를 추가했습니다. |
| 조직 정책 제약 조건을 사용하는 동안 Customer Journey Analytics 보고서를 Google Cloud Platform으로 내보낼 때 필요한 정보 | Customer Journey Analytics 보고서를 Google Cloud Platform으로 내보내기에 대한 [클라우드 내보내기 위치 구성](/help/components/exports/cloud-export-locations.md) 설명서에 Adobe 소유의 Google Cloud Platform 조직 ID를 추가했습니다. <p>이 정보는 Google Cloud Platform에서 [조직 정책 제한 사항](https://cloud.google.com/storage/docs/org-policy-constraints)을 사용하는 조직에만 필요합니다.</p> |
| 프로젝트에 구성 요소를 추가하는 방법에 대한 설명서 | [Analysis Workspace에서 프로젝트에 다양한 유형의 구성 요소를 추가](/help/components/use-components-in-workspace.md)하는 방법에 대한 일반 정보가 추가되었습니다. |
| 데이터 내보내기 사용 사례 | [데이터 내보내기 사용 사례](/help/use-cases/data-export/overview.md)와 Experience Platform 및 Customer Journey Analytics 기능을 사용하여 이러한 사용 사례를 구현하는 방법을 설명하는 새로운 문서 세트 |
| Adobe Analytics에서 Customer Journey Analytics로 업그레이드하는 방법에 대한 새로운 설명서 | Adobe Analytics에서 Customer Journey Analytics로 업그레이드하는 조직의 경우 조직의 현재 Adobe Analytics 구현 및 장기 목표를 기반으로 염두에 두어야 할 다양한 업그레이드 옵션 등 고려 사항이 많습니다.<p>이제 새로운 문서 리소스를 통해 다음 내용을 더 효과적으로 이해할 수 있습니다.</p><ul><li>존재하는 다양한 업그레이드 경로</li><li>조직의 현재 Adobe Analytics 구현에 따라 사용 가능한 업그레이드 경로</li><li>각 업그레이드 경로의 장점과 단점</li><li>각 업그레이드 경로에 대한 단계별 지침</li><li>내역 데이터 처리 시 고려 사항</li><li>등</li></ul><p>[Customer Journey Analytics로 업그레이드를 시작](/help/getting-started/cja-upgrade/cja-upgrade-getstarted.md)하십시오.</p> |
| 사용자 정의 날짜 범위에 대한 설명서 업데이트 | 현재 제품 기능 및 디자인과 일치하도록 [예시 날짜 범위](/help/components/date-ranges/custom-date-ranges.md)와 관련된 스크린샷 및 절차를 업데이트했습니다. |
| 치수에 대한 개요 정보 | [치수](/help/components/dimensions/overview.md)에 대한 정보를 추가했습니다. |
| 소스 커넥터의 예시 | 데이터 수집에 [소스 커넥터를 사용](/help/data-ingestion/sources.md#use-a-source-connector)하는 방법을 설명할 때 사용할 수 있는 소스 커넥터의 예시를 추가했습니다. |
| **2024년 4월** | |
| 예측 통계 기법 | [예측 서비스에 사용되는 통계 기법](../analysis-workspace/c-forecast/statistics-forecasting.md)을 설명하는 문서를 추가했습니다. |
| 높은 카디널리티 차원에서 전체 테이블 내보내기를 권장하는 정보 추가 | [높은 카디널리티 차원에 대한 모범 사례](/help/components/dimensions/high-cardinality.md)에서 높은 카디널리티 차원에 대해 전체 테이블 내보내기를 사용하는 것을 권장하는 글머리 기호를 추가했습니다. |
| 모바일 스코어카드의 인텔리전트 캡션에 대한 설명서를 추가했습니다. | [인텔리전트 캡션](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-dashboards/manage-scorecard#captions)은 비분석가가 분석가의 도움 없이도 데이터를 더 잘 이해할 수 있도록 도와줍니다. |
| Adobe Product Analytics 기능에 대한 새로운 설명서 | <ul><li>[기능 매트릭스](/help/guided-analysis/types/funnel.md)</li><li>향상된 [유지](/help/guided-analysis/types/retention.md)</li><li>[단계의 향상된 인사이트](/help/guided-analysis/types/funnel.md)</li><li>단일 이동 단계 내에서 이벤트 비교</li></ul> |
| **2024년 3월** | |
| &quot;다음에서 사용&quot; 열에 대한 사용량 정보는 2023년 9월 이후부터 사용 가능 | [프로젝트 랜딩 페이지](/help/getting-started/landing.md)의 **다음에서 사용** 열에 대한 사용량 정보는 2023년 9월 이후부터 제공된다는 점을 명확히 했습니다. |
| 프로젝트 전용 Workspace 구성 요소에 대한 권한 향상의 설명서를 추가했습니다. | 다른 사용자와 프로젝트를 공유하는 경우 해당 사용자는 공유 프로젝트에 임베드된 [빠른 세그먼트](/help/components/segments/seg-quick.md) 및 기타 프로젝트 전용 구성 요소를 편집할 수 있습니다. |
| **2024년 2월** | |
| 프로젝트 공유 설명서 업데이트 | [공유된 프로젝트를 보는 방법](/help/analysis-workspace/curate-share/share-projects.md#view-projects-shared-with-you)에 대한 정보를 추가했습니다.<p>[개별 또는 여러 프로젝트 공유](/help/analysis-workspace/curate-share/share-projects.md#share-a-specific-project-role)에 대한 정보가 간소화되었습니다.</p> |
| 클라우드 내보내기 위치를 구성할 때 Azure SAS 및 Azure RBAC에 파일을 업로드하기 위한 권한 요구 사항이 추가되었습니다. | [클라우드 내보내기 계정을 구성](/help/components/exports/cloud-export-accounts.md)하고 [클라우드 내보내기 위치를 구성](/help/components/exports/cloud-export-locations.md)할 때 Azure SAS 및 Azure RBAC에 파일을 업로드하기 위한 정확한 권한 요구 사항을 추가했습니다. |
| 클라우드 내보내기 위치를 구성할 때 Amazon S3 Role ARN 및 GCP 버킷에 파일을 업로드하기 위한 권한 요구 사항이 추가되었습니다. | [클라우드 내보내기 위치를 구성](/help/components/exports/cloud-export-locations.md)할 때 Amazon S3 Role ARN 및 Google Cloud Platform 버킷에 파일을 업로드하기 위한 정확한 권한 요구 사항을 추가했습니다. |
| 제품 관리자는 항상 전체 테이블을 내보낼 수 있는 권한이 있음을 명확히 함 | 제품 관리자 역할이 할당된 사용자는 기본적으로 Analysis Workspace에서 전체 테이블을 내보낼 수 있다는 점을 명확히 하기 위해 다음과 같이 변경했습니다. <ul><li>[제품 관리자 기본 권한](/help/technotes/access-control.md#product-admin-default-permissions)에 새로운 글머리 기호를 추가했습니다.</li><li>[전체 테이블을 클라우드로 내보내기 위한 최소 요구 사항](/help/analysis-workspace/export/export-cloud.md#minimum-requirements)을 아래에 메모를 추가했습니다.</li></ul> |
| Adobe Analytics에서 구성 요소 마이그레이션 중에 세그먼트가 다시 생성됨을 명시했습니다. | [Adobe Analytics 사용자를 위한 사용 안내서](/help/getting-started/aa-to-cja-user.md)에 구성 요소 마이그레이션 프로세스의 일부로 Adobe Analytics에서 세그먼트가 자동으로 다시 생성되므로 수동으로 다시 생성할 필요가 없음을 명시했습니다. |
| 생략된 레코드 세부 정보 | 연결에서 생략된 레코드 세부 정보 기능의 설명서를 추가했습니다. 자세한 내용은 [연결 세부 정보](../connections/manage-connections.md#connection-details)를 참조하십시오. |
| **2024년 1월** | |
| 예측 | 자유 형식 테이블 및 선 차트에서 지원되는 시간 세부 기간(시간별, 일별, 주별, 월별, 연간)을 사용하여 표준 또는 계산된 지표를 예측하는 새로운 Analysis Workspace 기능인 [예측](../analysis-workspace/c-forecast/forecasting.md)에 대한 문서를 추가했습니다. |
| 전체 테이블을 내보낼 때 계정 및 위치 추가에 대한 설명서를 업데이트했습니다. | [Analysis Workspace에서 전체 테이블을 내보낼 경우](/help/analysis-workspace/export/export-cloud.md#export-full-tables-from-analysis-workspace) 새 계정 또는 위치를 구성할 때 사소한 인터페이스 업데이트를 반영하도록 설명서를 업데이트했습니다.<p>이제 새로운 [!UICONTROL **계정 추가**] 옵션을 [!UICONTROL **계정**] 드롭다운 메뉴에서 사용할 수 있습니다. 이전에는 [!UICONTROL **위치 이름**] 드롭다운 메뉴 옆의 버튼으로 사용할 수 있었던 [!UICONTROL **위치 추가**] 옵션을 이제 메뉴 자체에서 사용할 수 있습니다. |
| Adobe Analytics에서 마이그레이션할 때 새로운 구성 요소 마이그레이션 정보 | Adobe Analytics 관리 안내서에서 문서화된 새로운 [구성 요소 마이그레이션](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/component-migration/prepare-component-migration.html?lang=ko) 기능을 참조하는 [Adobe Analytics의 발전](/help/getting-started/aa-to-cja.md)에 정보를 추가했습니다. |
| 특정 정보는 관리자만 사용할 수 있음을 명시했습니다. | 시스템 관리자만 사용할 수 있는 [계산된 지표 관리자](/help/components/calc-metrics/cm-workflow/cm-manager.md) 및 [세그먼트 관리자](/help/components/segments/seg-manage.md)에 “마지막 사용” 및 “다음에서 사용” 열에 대한 정보가 추가되었습니다. |
| 데이터 세트 내보내기에 필요한 권한 | 데이터 세트를 클라우드 대상으로 내보내는 데 [필요한 권한](/help/technotes/access-control.md)을 설명하는 정보를 추가했습니다. |
| 연결 관리 | 고객 피드백을 기반으로 [연결 관리](../connections/manage-connections.md) 문서를 업데이트했습니다. |
| 파생 필드 | 함수 [제한](/help/data-views/derived-fields/derived-fields.md#limitations) 요약과 함수에 사용되는 [연산자](/help/data-views/derived-fields/derived-fields.md#operators) 수를 결정하는 방법에 대한 설명을 추가했습니다. |

{style="table-layout:auto"}


## 2023

| 기능 | 설명 |
| --- | --- |
| **2023년 12월** | |
| 데이터 센터 | Customer Journey Analytics [호스팅 위치](../technotes/data-centers.md)에 대한 문서를 추가했습니다. |
| 가드레일 | Customer Journey Analytics [가드레일](../technotes/guardrails.md)을 나열한 문서를 추가했습니다. |
| 통화 전환 업데이트 | [통화 전환을 구성](/help/data-views/component-settings/format.md)하는 방법에 대한 설명서를 명시하였습니다. |
| 예외 항목 탐지 설명서 업데이트 | 예외 항목 탐지에 대한 설명서는 가상 분석가와 관련된 이전 섹션에 있었습니다. 다음 사항이 변경되었습니다. <ul><li>가상 분석가라는 용어는 설명서에서 제거되었습니다.</li><li>[예외 항목 탐지](/help/analysis-workspace/c-anomaly-detection/anomaly-detection.md)에 대한 섹션이 Analysis Workspace 섹션 바로 아래로 이동되었습니다.</li></ul> |
| **2023년 10월** | |
| 목표/대상 설정에 대한 파생 필드 사용 | 파생 필드를 사용하여 목표/대상을 설정하고 이를 보고하는 방법을 설명하는 [사용 사례](/help/use-cases/data-views/derived-fields/goals-using-derived-fields.md) 문서를 추가했습니다. |
| 클라우드로 전체 테이블 내보내기 | 수백만 개의 Workspace 행이 있는 전체 테이블을 클라우드 대상으로 내보내는 방법에 대한 설명서를 추가했습니다. <p>전체 테이블 내보내기 기능은 연결된 테이블에서 최대 5개의 분류, 5개의 지표, 세그먼트 및 계산된 지표를 모두 지원하며 Workspace 내에서 디자인된 데이터 테이블을 일회성 또는 예약된 게재로 제공합니다. 이는 현재 Data Warehouse에서 사용할 수 없지만 자주 요청되는 새로운 기능을 다수 포함하는 Adobe Analytics의 Data Warehouse 보고서에 대한 개선 사항입니다.</p><p>자세한 내용은 [클라우드로 Customer Journey Analytics 보고서 내보내기](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/export-cloud.html?lang=ko)를 참조하십시오. |
| 보고 활동 관리자 | 보고 활동 관리자에 대한 설명서를 추가했습니다. <p>보고 활동 관리자를 사용하면 조직에서의 각 연결에 대한 보고 용량을 확인할 수 있습니다. 이는 관리자에게 보고 사용량에 대해 상세한 가시성을 제공하며 최대 보고 시간 동안 발생할 수 있는 용량 문제를 쉽게 진단하고 해결할 수 있도록 해 줍니다.</p> <p>다음 새 문서가 추가되었습니다.<ul><li>[보고 활동 관리자 개요](/help/reporting-activity-manager/reporting-activity-overview.md)</li><li>[보고 활동 관리자에서 보고 활동 보기](/help/reporting-activity-manager/reporting-activity.md)</li><li>[보고 활동 관리자에서 요청 취소](/help/reporting-activity-manager/reporting-activity-cancel-requests.md)</ul> |
| 관리 페이지의 새로운 열 | 이제 [계산된 지표 관리자](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager.html?lang=ko)와 [세그먼트 관리자](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-filters/manage-filters.html?lang=ko)에서 사용할 수 있는 새로운 열을 문서화했습니다. |
| Adobe Analytics와의 비교 | Customer Journey Analytics와 Adobe Analytics의 차이점을 비교하고 이해하기 위한 소개로 [개요 페이지](../getting-started/aa-vs-cja/overview.md)를 추가했습니다. |
| 추가 파생 필드 기능 | 새로운 [`Lookup`](/help/data-views/derived-fields/derived-fields.md#lookup) 기능의 설명서를 업데이트했습니다. |
| **2023년 9월** | |
| 미디어 재생 소요 시간 패널에 대한 문서의 구조가 업데이트되었습니다 | 미디어 재생 소요 시간이라는 폴더를 제거하고 해당 폴더의 내용을 단일 문서([미디어 재생 소요 시간 패널](/help/analysis-workspace/c-panels/media-playback-time-spent.md))로 결합했습니다. <p>이 변경 사항으로 다른 패널의 설명서와 함께 더 일관된 형태를 갖추게 되었습니다.</p> |
| 추가 파생 필드 기능 | 새로운 [`Lowercase`](/help/data-views/derived-fields/derived-fields.md#lowercase) 및 [`Trim`](/help/data-views/derived-fields/derived-fields.md#trim) 기능과 함께 [`Classify`](/help/data-views/derived-fields/derived-fields.md#classify) 기능에 추가된 CSV 기능에 대한 설명서를 업데이트했습니다. |
| 지역 데이터 수집 | Customer Journey Analytics 사용 시 지역 데이터 수집에 대한 정보로 [FAQ](../getting-started/cja-faq.md#12-regional-data-collection)가 업데이트되었습니다. |
| **2023년 8월** | |
| 미디어 재생 소요 시간 패널 | 가독성이 향상되도록 [미디어 재생 소요 시간 패널](/help/analysis-workspace/c-panels/media-playback-time-spent.md)의 콘텐츠가 업데이트되었습니다. |
| Report Builder 개선 사항 | 예약된 작업 다운로드에 대한 정보를 제공하기 위해 [통합 문서 예약](/help/report-builder/schedule-reportbuilder.md) 콘텐츠가 업데이트되었습니다. 시작 일자를 차원으로 사용하기 위한 정보를 제공하기 위해 [데이터 블록 만들기](/help/report-builder/create-a-data-block.md) 콘텐츠가 업데이트되었습니다. |
| 예약된 프로젝트 관리에 대한 콘텐츠를 이동했습니다. | Analytics 구성 요소 안내서에 [예약된 프로젝트](/help/components/scheduled-projects-manager.md)라는 새 문서를 만들었습니다. 이 콘텐츠는 이전에 Analytics 도구 안내서의 [프로젝트 예약](/help/analysis-workspace/export/t-schedule-report.md) 문서에 있었습니다. |
| Adobe Customer Journey Analytics 기능 지원 | Adobe Analytics와 비교하여 Customer Journey Analytics의 세션화 기능에 대한 *새로운 방식으로 지원됨* 테이블에 정보가 추가되었습니다. [자세히 알아보기](../getting-started/aa-vs-cja/cja-aa.md#supported-in-a-new-way) |
| Adobe Analytics의 발전 | 파생 필드 마케팅 채널 기능 템플릿을 참조하여 *마케팅 채널 (재)구성* 섹션이 업데이트되었습니다. [자세히 알아보기](../getting-started/aa-to-cja.md#3-reconfigure-your-marketing-channels) |
| 모바일 애플리케이션 및 기타 플랫폼용 데이터 수집 빠른 시작 안내서 | Customer Journey Analytics에서 모바일 애플리케이션 또는 기타 플랫폼(예: 데스크탑 애플리케이션, 콘솔 게임, 셋톱 박스 및 IoT 디바이스의 애플리케이션)에서 데이터를 수집하고 사용하는 방법을 설명하는 데이터 수집 빠른 시작 안내서가 추가되었습니다. [자세히 알아보기](../data-ingestion/data-ingestion.md) |
| **2023년 7월** | |
| 세션 설정 | 이 데이터 보기 설정에 대한 주제가 추가되었습니다. [자세히 알아보기](/help/data-views/session-settings.md) |
| Adobe Product Analytics | Adobe Product Analytics는 Customer Journey Analytics에서 크로스 채널 데이터 및 인사이트와 상호 작용하는 새로운 방법입니다. 이러한 새로운 기능을 통해 제품 팀은 [가이드 분석](/help/guided-analysis/overview.md) 워크플로를 통해 제품 경험에 대한 데이터 및 인사이트를 자체 관리할 수 있습니다&#x200B;. |
| 파생 필드 | [파생 필드](/help/data-views/derived-fields/derived-fields.md)를 사용하면 사용자 정의 가능한 규칙 빌더를 통해 즉석에서 (흔히 복잡한) 데이터 조작을 정의할 수 있습니다. |
| 프로필 및 조회 데이터에 대한 조회 지원이 확장됨 | 프로필 또는 조회 데이터 세트 내 필드의 조회로 데이터 세트를 추가하는 기능을 제공합니다. 이전에는 이벤트 데이터 세트만 지원되었습니다. [자세히 알아보기](/help/connections/create-connection.md) |
| Report Builder 개선 사항 | <ul><li>[여러 데이터 블록에 대해 셀에서 필터링합니다](/help/report-builder/select-data-view.md)</li><li>[행 및 열 헤더를 표시하거나 숨깁니다](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/create-a-data-block.html?lang=ko#build-the-data-block)</li></ul> |
| Edge Network 지역 조회 | [Datastream 설정](https://experienceleague.adobe.com/docs/experience-platform/edge/datastreams/configure.html?lang=ko) 통합 지리적 데이터를 제공하는 지역 조회 서비스를 제공합니다. |
| **2023년 6월** | |
| 크로스 채널 분석 및 결합 | 결합을 활성화하고 이 결합을 사용하여 크로스 채널 분석을 향상할 수 있는 방법을 추가로 명확히 하기 위한 향후 변경 사항을 예상하여 크로스 채널 분석 기능과 관련된 문서가 [크로스 채널 분석](../use-cases/cross-channel/cross-channel.md)을 Customer Journey Analytics 기능 및 사용 사례로 참조하고 [결합](../stitching/overview.md)을 이를 달성하기 위한 중요한 기능으로 참조하도록 편집되었습니다. |
| Customer Journey Analytics 데이터 보기에 대한 PowerBI 및 Tableau 액세스 | Customer Journey Analytics BI 확장 기능을 통해 SQL은 Customer Journey Analytics에서 정의한 데이터 보기에 액세스할 수 있습니다. [자세히 알아보기](/help/data-views/bi-extension.md) |
| Adobe Journey Optimizer 데이터 보기 | Customer Journey Analytics 관리자는 Customer Journey Analytics에서 “AJO 데이터 보기(샌드박스-이름)”의 일부 추가 데이터 보기에 액세스할 수 있습니다. [자세히 알아보기](https://experienceleague.adobe.com/ko/docs/journey-optimizer/using/reporting/channel-report/reporting-configuration) |
| 통화 전환 | [통화 전환](../data-views/component-settings/format.md#currency) 지원에 대한 설명서가 업데이트되었습니다. |
| 계산된 지표 업데이트 | 현재 Customer Journey Analytics 기능에 맞추기 위해 계산된 지표 설명서가 다음과 같이 업데이트되었습니다. <ul><li>Customer Journey Analytics에서 제공하는 [기본 계산된 지표](/help/components/calc-metrics/default-calcmetrics.md) 목록이 업데이트됨</li><li>여러 계산된 지표 문서에서 업데이트된 스크린샷 및 절차 </li></ul> |
| **2023년 5월** | |
| 딥 링크(모바일 앱) 설명서 | 사용자가 앱의 스코어카드 프로젝트로 바로 연결되는 스코어카드 링크를 보낼 수 있습니다. [자세히 알아보기](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=ko#share-scorecards-using-a-shareable-link) |
| Report Builder의 “셀에서 데이터 보기 선택”에 관한 문서 | 이 기능을 사용하면 사용자가 셀에서 데이터 블록에 대한 데이터 보기를 선택할 수 있습니다. [자세히 알아보기](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/select-data-view.html?lang=ko) |
| Analytics 대시보드 앱(모바일 앱)에 대한 홈 화면 업데이트 설명서 | 새롭게 업데이트된 홈 화면에서는 모든 스코어카드를 하나의 통합된 스코어카드 목록에서 볼 수 있습니다. [자세히 알아보기](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/executive.html?lang=ko#use-dashboards) |
| 최적화 업데이트 | [Customer Journey Analytics 성능 최적화](/help/technotes/optimizing-performance.md)에 대한 문서가 업데이트됨 |
| Analysis Workspace 개요 | 보다 일반적인 개요 정보와 관련 콘텐츠에 대한 링크를 포함하도록 [Analysis Workspace 개요](/help/analysis-workspace/home.md)가 업데이트되었습니다. |
| 프로젝트 만들기 | Analysis Workspace에서 [프로젝트 만들기](/help/analysis-workspace/build-workspace-project/create-projects.md) 방법을 자세히 설명하는 새 문서를 만들었습니다. |
| 왼쪽 레일의 구성 요소 정렬 | 왼쪽 레일의 구성 요소 목록 정렬에 대한 정보가 추가되었습니다.[구성 요소 개요](/help/components/overview.md)의 “구성 요소 목록 검색, 필터링 및 정렬” 섹션을 참조하십시오. |
| 자유 형식 테이블에서 동적 차원이 포함된 행 삭제 | X 아이콘을 사용하여 동적 차원이 포함된 특정 행을 신속하게 삭제하는 방법에 대한 정보가 추가되었습니다. [테이블 필터링 및 정렬](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md)의 “테이블에서 특정 행을 신속하게 제외” 섹션을 참조하십시오. |
| 패널 내에 시각화를 추가하는 버튼 | 시각화를 빠르게 추가할 수 있는 Analysis Workspace의 각 패널 하단에 있는 새로운 버튼에 대한 정보가 추가되었습니다. [시각화 개요](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md)의 “패널에 시각화 추가” 섹션을 참조하십시오. |
| 인텔리전트 캡션 설명서 | 라인 시각화의 [자연어 요약](/help/analysis-workspace/visualizations/intelligent-captions.md)으로 사용자를 위한 스토리텔링을 풍부하게 합니다. |
| 파생 필드 | [파생 필드](../data-views/derived-fields/derived-fields.md) 기능에 대한 설명서를 추가했습니다. |
| **2023년 4월** |  |
| 세그먼트를 차원으로 사용하는 방법에 대한 비디오 | 세그먼트를 차원으로 사용하는 것에 대한 비디오를 업데이트했습니다. <p>이 비디오는 [세그먼트 만들기](/help/components/segments/seg-create.md) 페이지에 연결되어 있습니다.</p> <p>다음은 [Analysis Workspace에서 차원으로 세그먼트 사용](https://experienceleague.adobe.com/docs/customer-journey-analytics-learn/tutorials/components/filters/use-filters-as-dimensions.html?lang=ko) 비디오에 대한 직접 링크입니다.</p> |
| 세그먼트 설명서 | [세그먼트 빌더](/help/components/segments/seg-builder.md)를 사용하는 방법에 대한 문서를 추가했습니다. <p>[세그먼트 만들기](/help/components/segments/seg-create.md) 및 [세분화 개요](/help/components/segments/seg-overview.md)의 설명서를 간소화했습니다.</p> |
| 실험 패널 설명서 업데이트 | [비무작위로 지정되는 차원 해석](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/experimentation.html?lang=ko#non-randomized)에 대한 섹션을 추가했습니다. |
| 프로젝트 세그먼트(애드혹 및 빠른 세그먼트) | 프로젝트 세그먼트에 대한 설명서가 간소화되고 중복된 정보가 제거되었습니다. 애드혹 세그먼트를 만드는 단계는 이제 [빠른 세그먼트를 만드는 단계](/help/components/segments/seg-quick.md)와 결합됩니다. |
| **2023년 3월** | |
| 의사 결정 관리 데이터 통합 | [Customer Journey Analytics에 Adobe Journey Optimizer 의사 결정 관리 데이터 통합](/help/integrations/ajo-od.md) 방법을 설명하는 콘텐츠를 추가했습니다. |
| 모바일 스코어카드의 데이터 스토리 만들기 | [데이터 스토리](/help/mobile-app/create-scorecard.md#create-data-stories)는 지원 데이터 포인트, 비즈니스 컨텍스트 그리고 하나의 중심 주제 또는 지표를 중심으로 빌드된 관련 지표의 모음입니다. |
| 업데이트된 기능 지원 | Customer Journey Analytics에서 사용할 수 있지만 AA에서는 사용할 수 없거나 지원되지 않는 기능 테이블로 [Customer Journey Analytics 기능 지원](/help/getting-started/aa-vs-cja/cja-aa.md)을 업데이트했습니다. |
| 기본 계산된 지표 | [Adobe에서 제공하는 기본 계산된 지표](/help/components/calc-metrics/default-calcmetrics.md)를 설명하는 내용이 추가되었습니다. |
| 데이터 사전 | <p>데이터 사전의 [개요](/help/components/data-dictionary/data-dictionary-overview.md), [보기](/help/components/data-dictionary/view-data-dictionary.md), [편집](/help/components/data-dictionary/edit-entries-data-dictionary.md), 그리고 [모니터링](/help/components/data-dictionary/monitor-data-dictionary-health.md)을 포함하여 데이터 사전을 위해 새로운 설명서가 추가되었습니다.</p><p>데이터 사전 기능을 설명하기 위해 [구성 요소 설명 추가](/help/components/add-component-descriptions.md)의 정보가 업데이트되었습니다.</p> |
| 프로젝트 링크 공유(로그인 불필요) | <p>Analysis Workspace에 대한 액세스 권한이 없는 사람들과 프로젝트의 읽기 전용 링크를 공유하는 방법을 설명하도록 기존 설명서가 업데이트되었습니다.</p> <p>업데이트된 사용자 설명서에는 [프로젝트 공유](/help/analysis-workspace/curate-share/share-projects.md) 및 [공유 가능한 링크 만들기](/help/analysis-workspace/curate-share/shareable-links.md)가 포함되어 있습니다.</p> <p>관리자 옵션이 [환경 설정](/help/analysis-workspace/user-preferences.md)에 추가되었습니다.</p> |
| **2023년 2월** | |
| Customer Journey Analytics와 BI 솔루션 비교 | Customer Journey Analytics를 일반적인 BI 솔루션과 [비교](../getting-started/cja-vs-bi.md)한 새 문서. |
| 대상자 설명서에 대한 업데이트 | [지연 고려 사항](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=ko#latency)에 대한 새로운 섹션. |
| 대상자 설명서에 대한 업데이트 | 대상자가 생성된 후 Adobe는 각각의 새로운 [Customer Journey Analytics 대상자에 대해 Experience Platform 스트리밍 세그먼트](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=ko#after-audience-created)를 만듭니다. |
| Workspace 캘린더 및 날짜 범위 | 상대적 날짜 범위, 수식 계산 업데이트 및 캘린더 UI 변경 사항을 설명하도록 콘텐츠가 업데이트되었습니다. [상대 패널 날짜 범위 정보](/help/components/date-ranges/overview.md#custom-date-ranges)를 참조하십시오. |
| 모바일 스코어카드 | 비교 날짜 범위를 표시하고 숨기는 방법을 설명하는 새로운 문서 섹션. Customer Journey Analytics의 [비교 날짜 범위 표시](/help/mobile-app/create-scorecard.md#show-comparison-dates)를 참조하십시오. |
| **2023년 1월** | |
| 테이블 필터링 및 정렬 | [테이블 필터링 및 정렬](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md) 문서의 내용이 업데이트되었습니다(절차 추가 및 사용 가능한 옵션 설명 포함). 이 문서의 이름이 “테이블 페이지 매김, 필터링 및 정렬”에서 다른 이름으로 변경되었습니다. |
| 데이터 수집 빠른 시작 안내서 | Customer Journey Analytics에서 [데이터를 수집하고 사용](/help/data-ingestion/data-ingestion.md)하는 방법에 대한 새로운 설명서 섹션입니다. |
| Workspace 폴더 | [폴더 관리](/help/analysis-workspace/build-workspace-project/workspace-folders/about-folders.md) 전용 페이지입니다. |
| Workspace 사용자 환경 설정 | 이제 다양한 추가 사용자 환경 설정을 [환경 설정](/help/analysis-workspace/user-preferences.md)에서 사용할 수 있습니다. |
| Workspace 프로젝트용 자동 저장 | [프로젝트 저장](/help/analysis-workspace/build-workspace-project/save-projects.md)에 자동 저장 기능을 포함하도록 콘텐츠가 업데이트되었습니다. |
| 랜딩 페이지 | 새로운 랜딩 페이지에서 [랜딩 페이지](/help/getting-started/landing.md)가 업데이트됩니다. |
| 통합 문서 예약 | Report Builder에서 [통합 문서를 예약](/help/report-builder/schedule-reportbuilder.md)하는 방법에 대해 설명하는 전용 페이지입니다. |
| 프로필 및 조회 데이터 세트에 대한 오브젝트 배열 지원 | [오브젝트 배열 사용](/help/use-cases/object-arrays.md) 및 [Adobe Experience Platform 대상자 수집](/help/use-cases/data-ingestion/ingest-aep-segments.md) 기능 업데이트로 프로필 및 조회 데이터 세트에 오브젝트 배열 지원이 반영되었습니다. |

{style="table-layout:auto"}

## 2022

| 날짜 | 설명 업데이트 |
| --- | --- |
| **2022년 12월** |  |
| 2022년 12월 16일 | [Customer Journey Analytics 데이터 사용 관리](/help/technotes/estimate-usage.md)에 대한 새로운 주제입니다. |
| **2022년 10월** | |
| 2022년 10월 | [예약된 프로젝트에 대한 암호 보호](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/t-schedule-report.html?lang=ko#password) 관련 새로운 주제. 이 기능은 [HIPAA 준비](https://www.adobe.com/kr/trust/compliance/hipaa-ready.html)의 지원을 받습니다. |
| 2022년 10월 | [고객 관리형 키](/help/privacy/cmk.md)에 대한 새로운 주제. 이 기능은 [HIPAA 준비](https://www.adobe.com/kr/trust/compliance/hipaa-ready.html)의 지원을 받습니다. |
| 2022년 10월 | [Customer Journey Analytics 감사 로그](/help/privacy/audit-log.md)에 대한 새로운 주제. |
| 2022년 10월 | [주요 지표 요약](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/visualizations/key-metric.html?lang=ko) 시각화에 대한 새로운 주제. |
| 2022년 10월 | [데이터 보기의 날짜 및 날짜-시간 기능](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=ko#date)에 대한 새로운 섹션 |
| 2022년 10월 | 모바일 앱: [사용자 정의 상세 보기](https://experienceleague.adobe.com/docs/analytics/analyze/mobapp/create-scorecard.html?lang=ko#view-detail-slides)에 대한 새로운 주제. |
| 2022년 10월 | [Customer Journey Analytics 기능 지원](/help/getting-started/aa-vs-cja/cja-aa.md) 주제에 대한 업데이트. |
| **2022년 9월** | |
| 2022년 9월 | [Customer Journey Analytics로의 Google Analytics 데이터 마이그레이션](/help/use-cases/third-party/ga/overview.md)에 대한 새로운 사용 사례. |
| 2022년 9월 | Workspace의 [콤보 차트](/help/analysis-workspace/visualizations/combo-charts.md)에 대한 새로운 주제. |
| 2022년 9월 | Workspace의 [실험 패널](/help/analysis-workspace/c-panels/experimentation.md)에 대한 새로운 주제. |
| **2022월 8월** | |
| 2022년 8월 | [Analytics 소스 커넥터에 대한 교차 영역 지원](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=ko)에 대한 Adobe Experience Platform 문서. |
| 2022년 8월 | [Customer Journey Analytics 액세스 제어](/help/technotes/access-control.md)에 대한 문서가 대폭 업데이트되었습니다. |
| 2022년 8월 | [데이터 거버넌스 레이블 및 정책에 대한 Customer Journey Analytics 지원](/help/data-views/data-governance.md)에 관한 새 문서. |
| 2022년 8월 | [Analytics 소스 커넥터를 통해 전달되는 Analytics 데이터의 용어 비교](/help/getting-started/aa-vs-cja/terminology.md)에 대한 새 문서. |
| 2022년 8월 | [실시간 고객 프로필에 게시하는 대상자](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/audiences-overview.html?lang=ko)에 대한 새 설명서. |
| **2022년 7월** | |
| 2022년 7월 | [미디어 재생 소요 시간 패널](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-playback-timespent/media-playback-time-spent.html?lang=ko) 문서. |
| 2022년 7월 | [미디어 동시 뷰어 패널](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-concurrent-viewers.html?lang=ko) 문서. |
| 2022년 7월 | [첫 번째 세션](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=ko#new-repeat) 보고 문서. |
| **2022년 6월** | |
| 2022년 6월 | [AAID, ECID, AACUSTOMID 및 Analytics 소스 커넥터](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/cja-aa-comparison/aaid-ecid-adc.html?lang=ko) 관련 새로운 문서 |
| 2022년 6월 | [Adobe Analytics 처리 규칙, VISTA 및 분류 대 Analytics 소스 커넥터에 대한 데이터 준비](/help/getting-started/aa-vs-cja/pr-vista-dataprep.md)에 대한 새 문서. |
| 2022년 6월 | [가상 보고 환경 및 샌드박스 환경](/help/getting-started/aa-vs-cja/vrs-dataview-sandbox-adc.md)에 대한 새 문서. |
| 2022년 6월 | [Adobe Analytics 및 Customer Journey Analytics 보고 기능 간의 데이터 처리 비교](/help/getting-started/aa-vs-cja/data-processing-comparisons.md)에 대한 새 문서. |
| 2022년 6월 | [보고서 세트를 다른 스키마와 결합](/help/use-cases/aa-data/combine-report-suites.md)하는 것에 대한 새 문서. |
| 2022년 6월 | [모바일 스코어카드에서의 주석 공유](/help/components/annotations/mobile-annotations.md)에 대한 새 문서. |
| 2022년 6월 | [Customer Journey Analytics의 Analytics Labs](/help/labs/labs.md)에 대한 새 문서. |
| 2022년 6월 | [숫자 필드를 조회 키 및 조회 값으로 지원](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=ko#numeric)하는 것에 대한 새 섹션 |
| 2022년 6월 | [플로우 시각화 워크플로](/help/analysis-workspace/visualizations/c-flow/create-flow.md)에 대한 업데이트. |
| **2022년 5월** | |
| 2022년 5월 | Customer Journey Analytics에서 [연결 생성](/help/connections/create-connection.md)에 대한 문서가 대폭 업데이트되었습니다. |
| 2022년 5월 | [Customer Journey Analytics Report Builder에서 데이터 블록을 관리](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=ko)하는 방법에 대한 새 문서. |
| 2022년 5월 | [Adobe Experience Platform 대상자를 Customer Journey Analytics로 수집](/help/use-cases/data-ingestion/ingest-aep-segments.md)하는 것에 대한 새 문서. |
| **2022년 4월** | |
| 2022년 4월 | 에 대한 설명서 [차원 하위 문자열](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/substring.html?lang=ko). |
| 2022년 4월 | 새 [Adobe Analytics 사용자를 위한 Customer Journey Analytics 사용 안내서](/help/getting-started/aa-to-cja-user.md). |
| **2022년 3월** | |
| 2022년 3월 | 새 [Customer Journey Analytics 주석 API 설명서](https://developer.adobe.com/cja-apis/docs/endpoints/annotations/). |
| 2022년 3월 | [Workspace의 주석](/help/components/annotations/overview.md)에 대한 새로운 설명서. |
| 2022년 3월 | 내용 업데이트 [연결 크기 추정](/help/getting-started/cja-faq.md). |
| **2022년 2월** | |
| 2022년 2월 | Adobe Analytics에서 Customer Journey Analytics로 이동하는 관리자를 대상으로 한 새 안내서: [Adobe Analytics에서 Customer Journey Analytics로의 진화](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/aa-to-cja.html?lang=ko) |
| **2022년 1월** | |
| 2022년 1월 | [Customer Journey Analytics에서 바인딩 차원 및 지표 사용](/help/use-cases/data-views/binding-dimensions-metrics.md)에 대한 새로운 사용 사례 |
| 2022년 1월 | [바인딩 차원 및 지표](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/persistence.html?lang=ko#binding-dimension)와 새로운 [[!UICONTROL 처음 알려짐] 및 [!UICONTROL 마지막 알려짐] 할당 설정에 대한 새 기능 설명서 추가](/help/data-views/component-settings/persistence.md#allocation-settings) |
| 2022년 1월 | [Adobe Analytics 데이터를 Customer Journey Analytics의 Analytics 데이터와 비교하는 방법](https://experienceleague.adobe.com/docs/analytics-platform/using/troubleshooting/compare.html?lang=ko)에 대한 새 문서 |

{style="table-layout:auto"}

## 2021

| 날짜 | 설명 업데이트 |
| --- | --- |
| **2021년 11월** | |
| 2021년 11월 | 연결 세부 정보 페이지의 [[!UICONTROL 생략된 레코드]](/help/connections/manage-connections.md)에 대한 업데이트된 설명서 |
| **2021년 10월** | |
| 2021년 10월 | Customer Journey Analytics의 [Report Builder](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/rb-overview.html?lang=ko#)에 대한 설명서. |
| 2021년 10월 | Customer Journey Analytics [감사 로그](https://adobe.io/cja-apis/docs/endpoints/auditlogs/) API 설명서 |
| 2021년 10월 | 문서화된 [Analytics 대시보드의 시각화](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=ko#apply-visualizations) |
| 2021년 10월 | [!UICONTROL 연결] [데이터 보존](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=ko#set-rolling-window-for-connection-data-retention)을 위한 롤링 기간. |
| **2021년 9월** | |
| 2021년 9월 | [지표 중복 제거](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/metric-deduplication.html?lang=ko) 문서 |
| 2021년 9월 | [보고 시 일광 절약 시간 지원](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=ko#calendar) |
| 2021년 9월 | [고객 캘린더](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=ko#calendar) 설명서 |
| 2021년 9월 | [부울 필드](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/behavior.html?lang=ko) 설명서 |
| 2021년 9월 | 데이터 보기의 구성 요소 설정을 개별 파일로 나누었습니다.<ul><li>[[!UICONTROL 구성 요소] 설정 개요](/help/data-views/component-settings/overview.md)</li><li>[[!UICONTROL 기여도 분석] 구성 요소 설정](/help/data-views/component-settings/attribution.md)</li><li>[[!UICONTROL 비헤이비어] 구성 요소 설정](/help/data-views/component-settings/behavior.md)</li><li>[[!UICONTROL 포맷] 구성 요소 설정](/help/data-views/component-settings/format.md)</li><li>[[!UICONTROL 포함/제외] 구성 요소 설정](/help/data-views/component-settings/include-exclude-values.md)</li><li>[[!UICONTROL 지표 중복 제거] 구성 요소 설정](/help/data-views/component-settings/metric-deduplication.md)</li><li>[[!UICONTROL 값 없음] 구성 요소 설정](/help/data-views/component-settings/no-value-options.md)</li><li>[[!UICONTROL 지속성] 구성 요소 설정](/help/data-views/component-settings/persistence.md)</li><li>[[!UICONTROL 값 버킷팅] 구성 요소 설정](/help/data-views/component-settings/value-bucketing.md)</li></ul> |
| 2021년 9월 | Customer Journey Analytics에서 [보고서 세트 병합의 의미](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-faq.html?lang=ko#6.-considerations-when-merging-report-suites-in-cja)에 대한 새로운 섹션. |
| **2021년 8월** | |
| 2021년 8월 | Customer Journey Analytics의 향상된 [연결](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=ko) 경험에 대한 새로운 섹션. |
| 2021년 8월 | [데이터 보기 차원의 대소문자 구분](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=ko#configure-behavior-settings)에 대한 새로운 섹션. |
| **2021년 6월** | |
| 2021년 6월 | Workspace의 [이전 프로젝트 버전](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/build-workspace-project/save-projects.html?lang=ko#previous-version)에 대한 새로운 설명서. |
| **2021년 4월** | |
| 2021년 4월 | [지속성](/help/data-views/component-settings/persistence.md)에 대한 새로운 주제. |
| 2021년 4월 | Workspace의 예약된 프로젝트 지원에 대한 새로운 설명서. |
| 2021년 4월 | [향상된 데이터 보기 환경](/help/data-views/data-views.md)에 대한 새로운 주제. |
| 2021년 4월 | [Google Analytics 데이터 수집](/help/use-cases/third-party/ga/overview.md) 및 [해당 데이터 분석](/help/use-cases/third-party/ga/report.md)에 대한 새로운 주제. |
| 2021년 4월 | Workspace의 [예약된 보고서](/help/analysis-workspace/export/t-schedule-report.md)에 대한 주제를 추가했습니다. |
| 2021년 4월 | [Customer Journey Analytics에서 카디널리티가 높은 차원](/help/components/dimensions/high-cardinality.md)에 대한 새로운 주제. |
| **2021년 3월** | |
| 2021년 3월 | [Analytics 대시보드](/help/mobile-app/home.md) 지원에 대한 항목을 추가했습니다. |
| 2021년 3월 | Workspace의 [사용자 환경 설정](/help/analysis-workspace/user-preferences.md)에 대한 새로운 주제. |
| **2021년 2월** | |
| 2021년 2월 | [Adobe Experience Platform에서의 마케팅 채널 차원 사용](/help/use-cases/aa-data/marketing-channels.md)에 대한 새로운 주제. |
| 2021년 2월 | 새 [Customer Journey Analytics API](https://www.adobe.io/cja-apis/docs/) 설명서를 게시했습니다. |
| **2021년 1월** | |
| 2021년 1월 | [데이터 세트에 표준 조회 추가하기](/help/connections/standard-lookups.md)에 대한 새로운 주제입니다. |

{style="table-layout:auto"}

## 2020

| 날짜 | 설명 업데이트 |
| --- | --- |
| 2020년 11월 13일 | [크로스 채널 분석](/help/stitching/overview.md)에 대한 새로운 주제로 데이터 세트의 개인 ID를 다시 입력할 수 있고 여러 데이터 세트를 매끄럽게 결합할 수 있습니다. |
| 2020년 11월 13일 | [콜센터 및 웹 데이터 가져오기](/help/use-cases/cross-channel/call-center.md)에 대한 새로운 사용 사례가 추가되었습니다. |
| 2020년 11월 10일 | [FAQ](/help/getting-started/cja-faq.md)에 데이터 구성 요소 삭제의 의미에 대한 섹션을 추가했습니다. |
| 2020년 11월 2일 | [Customer Journey Analytics 기능 지원](/help/getting-started/aa-vs-cja/cja-aa.md) 페이지 업데이트 |
| 2020년 11월 | 연결을 위한 [채우기 제한 제거](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=ko#backfill-historical-data)에 대한 콘텐츠를 추가했습니다. |
| 2020년 10월 7일 목요일 | [결합된 이벤트 데이터 세트](/help/connections/combined-dataset.md)에 대한 주제를 추가했습니다. |
| 2020년 9월 15일 수요일 | [데이터 수집](/help/data-ingestion/data-ingestion.md)에 대한 주제를 추가했습니다. |
| 2020년 9월 2일 목요일 | [사용자 권한](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-overview.html?lang=ko) 섹션이 업데이트되었습니다. |
| 2020년 7월 | [개인 ID를 위한 ID 맵 옵션](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=ko)에 대한 정보가 추가되었습니다. |
| 2020년 7월 | [오브젝트 배열](/help/use-cases/object-arrays.md) 또는 “데이터 계층”에 대한 새로운 주제가 추가되었습니다. |
| 2020년 4월 14일 수요일 | [연결 만들기](/help/connections/create-connection.md) 주제의 최신 UI 업데이트 |
| 2020년 2월 27일 | [Customer Journey Analytics 기능 지원](/help/getting-started/aa-vs-cja/cja-aa.md)에 대한 업데이트 |
| 2019년 12월 | Customer Journey Analytics 설명서의 첫 번째 초안 |

{style="table-layout:auto"}
