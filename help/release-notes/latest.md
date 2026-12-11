---
title: 현재 Customer Journey Analytics 릴리스 노트
description: 현재 기간에 대한 새로운 기능, 해결된 문제 및 지연된 릴리스를 포함하여 최신 Customer Journey Analytics 릴리스 정보를 확인하십시오.
exl-id: e8eab856-34e0-4875-b441-b1e680b9e111
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/EQKhna8E33DddZQGWe3ASBKMY9r-UsfuUcJg7DMwH0w'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: ad333ea6-e90d-4c8f-8d61-9f8690784d6f
    internal-label: Templates
  - id: ad5685a0-8296-4a0c-814c-658c10b4af12
    internal-label: Content Analytics
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: d3c978ee-1ff0-4475-968a-721e2dd99ef1
    internal-label: Freeform tables
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: ee41180fa5d78c0f18c0e8b5025c2cb5e9c83c6c
workflow-type: tm+mt
source-wordcount: '1535'
ht-degree: 14%
---
# 최신 Customer Journey Analytics 릴리스 정보 (2026년 10월~12월)

**마지막 업데이트**: 2026년 12월 11일

이 릴리스 노트는 2026년 10월부터 12월까지의 릴리스 기간을 다룹니다. Adobe Customer Journey Analytics 릴리스는 기능 배포에 대한 보다 확장 가능한 단계별 접근 방식을 고려하는 [연속 게재 모델](releases.md)에서 작동합니다. 따라서 이들 릴리스 정보는 월별로 여러 차례 업데이트됩니다. 이들 릴리스 정보를 정기적으로 확인하십시오.

## 새로운 기능 또는 업데이트된 기능

| 기능 및 설명 | [롤아웃 시작](releases.md) | [일반 가용성](releases.md) |
| -----------|-----------|-----------|
| **Customer Journey Analytics MCP 서버에 대한 읽기 전용 권한**<br/>&#x200B;이제 관리자는 사용자에게 Customer Journey Analytics MCP 서버에 대한 읽기 전용 액세스 권한을 부여할 수 있습니다. 새 [!UICONTROL MCP 읽기 전용 액세스] 권한 항목은 사용자에게 프로젝트, 세그먼트 또는 계산된 지표를 만들지 않고도 모든 읽기 전용 도구에 액세스할 수 있도록 합니다.<p>기존 [!UICONTROL MCP 액세스] 권한 항목의 이름이 [!UICONTROL MCP 전체 액세스]&#x200B;(으)로 변경되었습니다. 이 권한이 있는 사용자는 구성 요소를 만들거나, 변경하거나, 삭제하는 도구를 포함하여 모든 도구에 대한 액세스 권한을 유지합니다.</p><p>자세한 내용은 Customer Journey Analytics MCP 서버 설명서에서 [권한 설정](https://developer.adobe.com/analytics-mcp/docs/guides/permissions)을 참조하십시오.</p> | | 2026년 10월 6일 |
| **대화 통찰력을 사용하여 Analysis Workspace에서 LLM 고객 경험 분석**<br/> Customer Journey Analytics은 이제 구조화되지 않은 채팅 데이터를 Analysis Workspace으로 가져와서 사용자의 자산 전체에서 발생하는 LLM 기반 탐색 및 구매 경험을 보고할 수 있습니다.<p>이 기능을 사용하여 다음과 같은 작업을 수행할 수 있습니다.</p><ul><li>Web SDK을 통해 대화형 에이전트(조직의 사용자 지정 에이전트 또는 Adobe Brand Concierge)의 프롬프트, 응답 및 에이전트 메타데이터를 수집합니다.</li><li>고객이 무엇을 묻고 있는지, 에이전트가 어떻게 반응하는지, 고객이 상호 작용에 대해 어떻게 느끼는지 이해할 수 있도록 의도, 톤 및 감정을 분석합니다.</li><li>기존 스키마, 데이터 세트 및 데이터 보기를 사용하여 규모에 맞게 분석한 다음 Analysis Workspace에서 통찰력을 표시합니다.</li><li>상담원 상호 작용을 더 광범위한 고객 여정과 연결하여 대화를 결과와 연결하여 전환, 참여 등에 대한 실질적인 영향을 측정할 수 있습니다.</li></ul><p>이전에는 LLM 기반 여정을 측정하기가 어렵고 기존 고객 경험에 연결하는 것이 거의 불가능했습니다.</p><p>자세한 내용은 [대화 인사이트](/help/conversation-insights/overview.md)를 참조하십시오.</p> | 2026년 10월 29일<p>(원래 2026년 9월 22일로 계획됨)</p> | TBD |
| **Adobe Brand Visibility 통합**<br/> AI 기반 검색이 실제 웹 사이트 참여 및 비즈니스 성과로 이어지는 방식을 측정할 수 있도록 Adobe Brand Visibility을 조직의 Customer Journey Analytics 데이터와 연결합니다.<p>자세한 내용은 [Adobe Brand Visibility 통합](/help/integrations/bv/bv.md)을 참조하세요.</p> | | 2026년 10월 8일 |
| **여정 캔버스: 백분율 비교**<br/>&#x200B;여정을 이전 기간과 비교할 때 이제 새로운 [!UICONTROL 백분율 비교] 옵션을 활성화하여 각 노드, 화살표 및 폴아웃의 백분율 점수 변경을 표시할 수 있습니다. 이 기능은 여정의 사람 수가 날짜 범위 간에 다른 경우에도 비교가 정확하게 유지되므로 노드 간 유지나 폴아웃과 같은 비율을 비교할 때 유용합니다.<p>자세한 내용은 [여정 캔버스 시각화 구성](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings)에서 &quot;백분율 비교&quot;를 참조하십시오.</p> | | 2026년 10월 19일 |
| **시각화에 있는 간결한 범례 레이블**<br/>&#x200B;이제 시각화 범례 레이블을 줄여서 한눈에 구분할 수 있습니다. [!UICONTROL 간결한 레이블] 설정은 모든 레이블이 공유하는 지표, 세그먼트, 차원 항목 또는 날짜 범위 이름을 제거하여 한 레이블을 다른 레이블과 구분하는 정보에 지능적으로 중점을 둡니다.<p>간결한 레이블 없이 모든 범례 레이블은 공유된 이름을 반복하므로 마우스를 가져갈 때만 차이가 표시되는 긴 레이블을 만들 수 있습니다.</p><p>간결한 레이블은 기본적으로 꺼져 있으며 스택 버전을 비롯한 영역, 막대, 콤보, 도넛, 막대 그래프, 가로 막대, 선 및 벤 시각화에 사용할 수 있습니다.</p><p>자세한 내용은 [간결한 레이블](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels)을 참조하십시오.</p> | | 2026년 10월 29일 |
| **구성 요소 및 프로젝트에 대한 설명을 자동으로 생성합니다.** <br/>이제 차원, 지표, 계산된 지표, 세그먼트 및 날짜 범위에 대한 설명을 자동으로 생성할 수 있습니다. 이를 통해 Workspace 사용자는 특히 큰 구성 요소 라이브러리가 있는 조직에서 사용할 구성 요소를 이해할 수 있습니다. <p>단일 구성 요소에 대한 설명을 생성하거나 동시에 여러 구성 요소에 대한 설명을 생성할 수 있습니다. 자세한 내용은 [자동으로 설명 생성](/help/components/add-component-descriptions.md#automatically-generate-descriptions)을 참조하세요.</p><p>[프로젝트를 저장](/help/analysis-workspace/build-workspace-project/save-projects.md)하거나 [프로젝트 정보 및 설정](/help/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings)에서 Workspace 프로젝트에 대한 설명을 생성할 수도 있습니다.</p> | 2026년 10월 29일 | 2026년 11월 18일 |
| **CX Enterprise Coworker: 콘텐츠에 대해 질문하기** <br/>이제 동료 채팅을 사용하여 Content Analytics에서 콘텐츠에 대한 정확한 답변을 얻을 수 있습니다. &quot;지난 분기에 가장 많은 매출을 올린 이미지는 무엇입니까?&quot;와 같은 특정 질문이나 &quot;우선 순위를 두어야 하는 콘텐츠는 무엇입니까?&quot;와 같은 일반적인 질문을 합니다. 동료는 Content Analytics 데이터가 구성되는 방식을 이해하고 숙련된 분석가가 적용할 수 있는 보고 규칙을 적용하므로 마케터와 다른 비즈니스 사용자는 깊이 있는 Content Analytics 전문 지식 없이도 신뢰할 수 있는 결과를 얻을 수 있습니다.<p>자세한 내용은 [동료 채팅으로 콘텐츠에 대해 질문하기](https://experienceleague.adobe.com/ko/docs/coworker/content/chat/use-cases/data-insights/content-performance/ask-content-questions)를 참조하세요.</p> | 2026년 10월 14일 | 2026년 11월 3일 |
| **동료의 제품 내 경험**<br/>&#x200B;이제 Analysis Workspace의 채팅 패널에서 동료가 사용할 수 있습니다. 동료는 사용자가 연 프로젝트를 컨텍스트로 사용하므로 프로젝트에 포함된 내용을 설명하지 않고도 분석에 대한 질문을 할 수 있습니다.<p>Coworker의 제품 내 경험을 사용하여 다음을 수행할 수 있습니다.</p><ul><li>열려 있는 프로젝트를 요약하고 통찰력을 찾은 다음 근본 원인 분석을 실행합니다.</li><li>자연어 프롬프트로 프로젝트를 빌드하고 편집합니다. 예를 들어, 패널 및 테이블을 추가하고, 데이터를 분류하고, 시각화 유형 및 날짜 범위를 변경하고, 세그먼트를 만들 수 있습니다.</li></ul><p>자세한 내용은 [Coworker의 제품 내 경험 사용](/help/analysis-workspace/coworker.md)을 참조하십시오.</p> | 2026년 10월 29일 | 2026년 12월 7일 |
| **Customer Journey Analytics API: 고급 날짜 트렌드 보고서**<br/>&#x200B;새 안내서에서는 날짜 범위 비교 및 세그먼트 추가 등 날짜 트렌드 보고서의 고급 기능에 대해 설명합니다.<p>자세한 내용은 Customer Journey Analytics API 설명서의 [고급 날짜 트렌드 보고서](https://developer.adobe.com/cja-apis/docs/endpoints/reporting/advanced)를 참조하십시오.</p> | | 2026년 11월 1일 |



### Customer Journey Analytics의 수정 사항

<!--The following list is up to Dec 11 @3:25pm-->

**Analysis Workspace**: AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-496176, AN-499785, AN-492837, AN-493675, AN-514215, AN-514246, AN-514354, AN-468343, AN-454991, AN-468242 467910 510057
**구성 요소**:
**연결**: AN-511812, AN-510612
**Content Analytics**: AN-497715
**안내가 있는 분석**: AN-504083, AN-504730
**내보내기**: AN-508165, AN-505906, AN-501209, AN-509041, AN-502746, AN-495079, AN-493500, AN-498685, AN-513644, AN-497063
**데이터 보기**: AN-511664, AN-506759, AN-505157, AN-501126, AN-503546, AN-504076, AN-504527, AN-497685, AN-497088, AN-496558, AN-460972, AN-442279, AN-517985
**데이터 수집**: AN-506709, AN-504179, AN-503622, AN-504626, AN-504563, AN-502231, AN-500536, AN-498557, AN-496372, AN-499561, AN-499778, AN-490474, AN-494240, AN-492237, AN-494263, AN-498784, AN-512235, AN-512119, AN-499061, AN-491239, AN-513388 509825
**구현**:
**Report Builder**: AN-507040, AN-503623, AN-498671, AN-496203, AN-495591, AN-499565, AN-499494, AN-502100, AN-513348, AN-452887, AN-441864, AN-377504
**보고**: AN-507802, AN-506816, AN-508473, AN-508011, AN-502941, AN-501642, AN-501548, AN-505577, AN-501963, AN-501894, AN-501767, AN-497724, AN-499212, AN-495639, AN-499369, AN-496254, AN-501809, AN-494375, AN-512476, AN-498854, AN-496975, AN-462471 463210 511755
**세그먼테이션**: AN-501768, AN-504667, AN-510436, AN-510285, AN-513289, AN-458284, AN-463078, AN-465305
**예약된 보고서**: AN-512029, AN-509009, AN-498635, AN-494373, AN-493900
**공유된 지표 및 차원**: AN-503177, AN-496649, AN-512578
**대상 분석**: AN-503070, AN-502214, AN-498642, AN-430065
**기타**: AN-458463

## 연기된 기능

| 기능 및 설명 | [롤아웃 시작](releases.md) | [일반 가용성](releases.md) |
| -----------|-----------|-----------|
| **전체 모집단 보고**<br/>&#x200B;이제 Customer Journey Analytics 연결에 있는 프로필 및 조회 데이터 세트에 정의된 엔터티를 분석하고 보고할 수 있습니다. 이러한 분석 및 보고는 이벤트 데이터 세트의 시간 기반 이벤트 시리즈를 능가합니다. <p>이 기능을 사용하면 비즈니스 고객 기반의 전체 범위를 반영하는 새로운 클래스의 쿼리, 지표 및 대상 정의를 사용할 수 있습니다.</p><p>(설명서 링크는 추후 제공됩니다.)</p> | | TBD<p>(원래 2026년 9월 22일로 계획됨)</p> |
| **스트리밍 미디어 서비스: 일정 데이터 지원** <br/>이제 과거 라이브 스트리밍 미디어 콘텐츠의 예약된 데이터를 업로드하여 시청자 수를 보다 쉽고 정확하게 추적할 수 있습니다.<p>다음은 일정 데이터 업로드를 지원하는 라이브 콘텐츠의 예입니다.</p><ul><li>FAST(무료 광고 지원 TV) 플랫폼</li><li>로컬 스트림</li><li>라이브 스포츠</li></ul><p>일정 데이터를 업로드하면 업로드 파일에서 지정한 시간 동안 실행된 개별 프로그램의 시청자 수 데이터를 추적할 수 있습니다. 특정 주제나 프로그램 세그먼트에 대한 시청자 수 데이터를 수집할 수도 있습니다.</p><p>이러한 기능은 스트리밍 미디어 컬렉션을 어떻게 구현하든 관계없이 사용할 수 있습니다.</p><p>이전에는 라이브 콘텐츠를 분석할 때 주어진 세션을 특정 프로그램에 정확하게 연결하는 것이 어려웠고, 주어진 세션을 개별 주제나 프로그램 세그먼트에 연결하는 것도 불가능했습니다.</p><p>자세한 내용은 [라이브 콘텐츠를 추적할 일정 데이터 업로드](https://experienceleague.adobe.com/ko/docs/media-analytics/using/media-use-cases/track-schedule-data)를 참조하십시오.</p> | 2025년 10월 29일 | TBD<p>(원래 2025년 10월 29일로 계획됨)</p> |

>[!MORELIKETHIS]
>
>* [2026년 이전 Customer Journey Analytics 릴리스 정보](/help/release-notes/2026.md)
>* [Adobe Analytics 릴리스 정보](https://experienceleague.adobe.com/ko/docs/analytics/release-notes/latest)
>* [스트리밍 미디어 컬렉션 릴리스 정보](https://experienceleague.adobe.com/ko/docs/media-analytics/using/release-notes/release-notes)
>* [CX Enterprise 릴리스 노트](https://experienceleague.adobe.com/ko/docs/release-notes/experience-cloud/current)
>* [Customer Journey Analytics 설명서 업데이트](/help/release-notes/doc-changes.md)
