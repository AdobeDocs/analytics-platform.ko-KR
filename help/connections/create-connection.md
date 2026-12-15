---
title: 연결 만들기 또는 편집
description: Customer Journey Analytics에서 Experience Platform 데이터 세트에 대한 연결을 만들거나 편집하는 방법을 알아봅니다.
exl-id: b4ac37ca-213b-4118-85e1-8e8f98553c6c
solution: Customer Journey Analytics
feature: Connections
role: Admin
TQID: 'https://experienceleague.adobe.com/90JULA8fFxPQSbVLHr3hJ8o5algJAfNz9SjjLFecyJc'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: cb6c7d24-631f-46e5-9e39-3a2705f73962
    internal-label: Calendar
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 95fa3554038b5e0e9336b8685a19c8fb783a8058
workflow-type: tm+mt
source-wordcount: '11058'
ht-degree: 85%
---
# 연결 만들기 또는 편집 {#create-or-edit-a-connection}

>[!CONTEXTUALHELP]
>id="cja_connections_recordsadded"
>title="추가된 레코드"
>abstract="선택한 데이터 세트에 대해 선택한 시간 간격 동안 연결에 추가된 레코드(행) 수입니다."

>[!CONTEXTUALHELP]
>id="cja_connections_recordsskipped"
>title="생략된 레코드"
>abstract="선택한 데이터 세트에 대해 선택한 시간 간격 동안 연결에 대한 데이터 전송 중에 생략된 레코드(행) 수입니다."

>[!CONTEXTUALHELP]
>id="cja_connections_recordsdeleted"
>title="삭제된 레코드"
>abstract="선택한 데이터 세트에 대해 선택한 시간 간격 동안 연결에서 제거된 레코드(행) 수입니다."

>[!CONTEXTUALHELP]
>id="cja_connection_lastadded"
>title="마지막으로 추가됨"
>abstract="연결로 전송된 데이터 세트의 최신 배치 타임스탬프입니다."

>[!CONTEXTUALHELP]
>id="cja_connection_enablerollingdatawindow"
>title="롤링 데이터 창 활성화"
>abstract="데이터 보존을 연결 수준에서 몇 개월 단위의 롤링 창으로 정의합니다."

>[!CONTEXTUALHELP]
>id="cja_connection_averagenumberofdailyuses"
>title="일일 평균 사용 수"
>abstract="전체 연결에 대해 예상되는 일일 이벤트 수 범위를 선택합니다."

>[!CONTEXTUALHELP]
>id="connections_recordsadded"
>title="추가된 레코드"
>abstract="선택한 데이터 세트에 대해 선택한 시간 간격 동안 연결에 추가된 레코드(행) 수입니다."

>[!CONTEXTUALHELP]
>id="connections_recordsskipped"
>title="생략된 레코드"
>abstract="선택한 데이터 세트에 대해 선택한 시간 간격 동안 연결에 대한 데이터 전송 중에 생략된 레코드(행) 수입니다."

>[!CONTEXTUALHELP]
>id="connections_recordsdeleted"
>title="삭제된 레코드"
>abstract="선택한 데이터 세트에 대해 선택한 시간 간격 동안 연결에서 제거된 레코드(행) 수입니다."

>[!CONTEXTUALHELP]
>id="connection_lastadded"
>title="마지막으로 추가됨"
>abstract="연결로 전송된 데이터 세트의 최신 배치 타임스탬프입니다."

>[!CONTEXTUALHELP]
>id="connection_enablerollingdatawindow"
>title="롤링 데이터 창 활성화"
>abstract="데이터 보존을 연결 수준에서 몇 개월 단위의 롤링 창으로 정의합니다."

>[!CONTEXTUALHELP]
>id="connection_averagenumberofdailyuses"
>title="일일 평균 사용 수"
>abstract="전체 연결에 대해 예상되는 일일 이벤트 수 범위를 선택합니다."

>[!CONTEXTUALHELP]
>id="connection_change_personid"
>title="ID 설정 변경 "
>abstract="연결 인터페이스에 수정 사항을 저장한 후 ID 설정을 변경하면 이 데이터 세트의 연결 데이터가 삭제됩니다. 새 설정을 기준으로 데이터 세트에서 데이터 채우기를 수동으로 시작해야 합니다.<br/><br/>삭제 프로세스가 완료될 때까지 보고가 지연될 수 있습니다."

>[!CONTEXTUALHELP]
>id="connection_change_accountid"
>title="계정 ID 변경"
>abstract="계정 ID를 변경하면 연결의 모든 기존 데이터가 삭제되고 새로운 계정 ID를 기반으로 데이터 세트의 모든 데이터가 다시 수집됩니다. 이 액션을 수행하면 비용이 발생할 수 있습니다. <br/><br/>**[!UICONTROL 계속]**&#x200B;을 선택하면 프로세스가 완료될 때까지 보고가 지연될 수 있습니다."

>[!CONTEXTUALHELP]
>id="connection_change_globalaccountid"
>title="글로벌 계정 ID 변경"
>abstract="글로벌 계정 ID를 변경하면 연결의 모든 기존 데이터가 삭제되고 새로운 글로벌 계정 ID를 기반으로 데이터 세트의 모든 데이터가 다시 수집됩니다. 이 액션을 수행하면 비용이 발생할 수 있습니다. <br/><br/>**[!UICONTROL 계속]**&#x200B;을 선택하면 프로세스가 완료될 때까지 보고가 지연될 수 있습니다."

>[!CONTEXTUALHELP]
>id="connection_change_opportunityid"
>title="기회 ID 변경"
>abstract="기회 ID를 변경하면 연결의 모든 기존 데이터가 삭제되고 새로운 기회 ID를 기반으로 데이터 세트의 모든 데이터가 다시 수집됩니다. 이 액션을 수행하면 비용이 발생할 수 있습니다. <br/><br/>**[!UICONTROL 계속]**&#x200B;을 선택하면 프로세스가 완료될 때까지 보고가 지연될 수 있습니다."

>[!CONTEXTUALHELP]
>id="connection_change_buyinggroupid"
>title="구매 그룹 ID 변경"
>abstract="구매 그룹 ID를 변경하면 연결의 모든 기존 데이터가 삭제되고 새로운 구매 그룹 ID를 기반으로 데이터 세트의 모든 데이터가 다시 수집됩니다. 이 액션을 수행하면 비용이 발생할 수 있습니다. <br/><br/>**[!UICONTROL 계속]**&#x200B;을 선택하면 프로세스가 완료될 때까지 보고가 지연될 수 있습니다."

>[!CONTEXTUALHELP]
>id="connection_change_persistentid"
>title="영구 ID 변경"
>abstract="영구 ID를 변경하면 연결의 모든 기존 데이터가 삭제되고 새로운 영구 ID를 기반으로 데이터 세트의 모든 데이터가 다시 수집됩니다. 이 액션을 수행하면 비용이 발생할 수 있습니다. <br/><br/>**[!UICONTROL 계속]**&#x200B;을 선택하면 프로세스가 완료될 때까지 보고가 지연될 수 있습니다."


>[!CONTEXTUALHELP]
>id="connection_use_primary_identity_namespace"
>title="기본 ID 네임스페이스 사용"
>abstract="각 이벤트 수준에서 **[!UICONTROL 기본]**&#x200B;으로 정의된 identityMap 네임스페이스를 자동으로 감지하고 사용합니다."
>additional-url="https://experienceleague.adobe.com/ko/docs/experience-platform/identity/features/namespaces" text="ID 네임스페이스 개요"


<!-- Start of contextual help entries for CJA connection dialogs -->

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_ajo"
>title="Customer Journey Analytics에서 이 연결 사용"
>abstract="이 옵션을 사용하면 Journey Optimizer 연결을 통해 Customer Journey Analytics의 고급 보고 기능을 활용할 수 있습니다. 이러한 기능을 통해 다음을 수행할 수 있습니다.<ul><li>Customer Journey Analytics 내에서 Journey Optimizer 데이터에 대한 심층 분석을 수행합니다.</li><li>Journey Optimizer 연결 및 관련 데이터 보기를 편집합니다.</li><li>여정 이벤트, 대화 경로 및 캠페인 성과를 분석합니다.</li></ul>**이 옵션을 활성화하면 연결 내 각 데이터 행은 Customer Journey Analytics의 매달 라이선스 데이터 행에 계산됩니다. 또한 이는 연결 사용 UI에 나타납니다.**<br><br/> Customer Journey Analytics에서 데이터 행을 추가로 사용하는 데 익숙한 경우에만 이 옵션을 살펴보시기 바랍니다. [자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/integrations/ajo){target="_blank"}"

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_ajo"
>title="Customer Journey Analytics에서 이 연결 제거"
>abstract="이 Journey Optimizer 연결은 현재 Customer Journey Analytics에서 사용되고 있습니다. 연결을 통해 다음과 같은 작업을 수행할 수 있습니다.<ul><li>Customer Journey Analytics 내에서 Journey Optimizer 데이터에 대한 심층 분석을 수행합니다.</li><li>Journey Optimizer 연결 및 관련 데이터 보기를 편집합니다.</li><li>여정 이벤트, 대화 경로 및 캠페인 성과를 분석합니다.</li></ul>**연결을 제거하면 Customer Journey Analytics에서 심층 분석을 더 이상 수행할 수 없습니다. 연결 및 관련 데이터 보기는 기본 상태로 재설정되며 더 이상 편집할 수 없습니다.**<br/><br/>**Customer Journey Analytics에서 이 연결에 대한 청구에는 연결이 제거된 전체 달에 대한 요금이 포함됩니다.**<br/><br/>&#x200B;연결이 Journey Optimizer에서 활성화 상태를 유지합니다. [자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/integrations/ajo){target="_blank"}"

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_brand_concierge"
>title="Customer Journey Analytics에서 이 연결 사용"
>abstract="이 옵션을 사용하면 Brand Concierge 연결을 통해 Customer Journey Analytics의 고급 보고 기능을 활용할 수 있습니다. 이러한 기능을 통해 다음을 수행할 수 있습니다.<ul><li>Customer Journey Analytics 내에서 Brand Concierge 데이터에 대한 심층 분석을 수행합니다.</li><li>Brand Concierge 연결 및 관련 데이터 보기를 편집합니다.</li><li>대화 참여, 감정 및 전환 지표를 분석합니다.</li></ul>**이 옵션을 활성화하면 연결 내 각 데이터 행은 Customer Journey Analytics의 매달 라이선스 데이터 행에 계산됩니다. 또한 이는 연결 사용 UI에 나타납니다.**<br><br/> Customer Journey Analytics에서 데이터 행을 추가로 사용하는 데 익숙한 경우에만 이 옵션을 살펴보시기 바랍니다. [자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates){target="_blank"}"

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_brand_concierge"
>title="Customer Journey Analytics에서 이 연결 제거"
>abstract="이 Brand Concierge 연결은 현재 Customer Journey Analytics에서 사용됩니다. 연결을 통해 다음과 같은 작업을 수행할 수 있습니다.<ul><li>Customer Journey Analytics 내에서 Brand Concierge 데이터에 대한 심층 분석을 수행합니다.</li><li>Brand Concierge 연결 및 관련 데이터 보기를 편집합니다.</li><li>대화 참여, 감정 및 전환 지표를 분석합니다.</li></ul>**연결을 제거하면 Customer Journey Analytics에서 심층 분석을 더 이상 수행할 수 없습니다. 연결 및 관련 데이터 보기는 기본 상태로 재설정되며 더 이상 편집할 수 없습니다.**<br/><br/>**Customer Journey Analytics에서 이 연결에 대한 청구에는 연결이 제거된 전체 달에 대한 요금이 포함됩니다.**<br/><br/>&#x200B;연결이 Brand Concierge에서 활성화 상태를 유지합니다. [자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates){target="_blank"}"

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_product_usage"
>title="Customer Journey Analytics에서 이 연결 사용"
>abstract="이 옵션을 사용하면 제품 사용 연결을 통해 Customer Journey Analytics의 고급 보고 기능을 활용할 수 있습니다. 이러한 기능을 통해 다음을 수행할 수 있습니다.<ul><li>Customer Journey Analytics 내에서 제품 사용 데이터에 대한 심층 분석을 수행합니다.</li><li>제품 사용 연결 및 관련 데이터 보기를 편집합니다.</li></ul>**이 옵션을 활성화하면 연결 내 각 데이터 행은 Customer Journey Analytics의 매달 라이선스 데이터 행에 계산됩니다. 또한 이는 연결 사용 UI에 나타납니다.**<br><br/> Customer Journey Analytics에서 데이터 행을 추가로 사용하는 데 익숙한 경우에만 이 옵션을 살펴보시기 바랍니다. [자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/tools/product-usage/usage-overview){target="_blank"}"

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_product_usage"
>title="Customer Journey Analytics에서 이 연결 제거"
>abstract="이 제품 사용 연결은 현재 Customer Journey Analytics에서 사용되고 있습니다. 연결을 통해 다음과 같은 작업을 수행할 수 있습니다.<ul><li>Customer Journey Analytics 내에서 제품 사용 데이터에 대한 심층 분석을 수행합니다.</li><li>제품 사용 연결 및 관련 데이터 보기를 편집합니다.</li></ul>**연결을 제거하면 Customer Journey Analytics에서 심층 분석을 더 이상 수행할 수 없습니다. 연결 및 관련 데이터 보기는 기본 상태로 재설정되며 더 이상 편집할 수 없습니다.**<br/><br/>**Customer Journey Analytics에서 이 연결에 대한 청구에는 연결이 제거된 전체 달에 대한 요금이 포함됩니다.**<br/><br/>&#x200B;연결이 제품 사용에 대해 활성화 상태를 유지합니다. [자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/tools/product-usage/usage-overview){target="_blank"}"

>[!CONTEXTUALHELP]
>id="connections_useincja_legal_section_section"
>title="법적 영향"
>abstract="Customer Journey Analytics를 사용하면 통합 데이터 볼륨에 따라 추가 비용이 발생할 수 있습니다. [Customer Journey Analytics 청구 및 사용에 대한 세부 정보](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-connections/manage-connections#connections-usage)를 참조하십시오."


>[!CONTEXTUALHELP]
>id="connections_useincja_exl_ajo_learn_more"
>title="자세히 알아보기"
>abstract="[자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-connections/manage-connections#connections-usage)"

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_brand_concierge_learn_more"
>title="자세히 알아보기"
>abstract="[자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates)"

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_product_usage_learn_more"
>title="자세히 알아보기"
>abstract="[자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics-platform/using/tools/product-usage/usage-overview)"

<!-- End of contextual help entries for CJA connection dialogs -->


연결 생성과 편집 워크플로 환경은 모든 데이터 세트 및 연결 구성 설정을 보조 워크플로와 함께 화면 중앙으로 가져옵니다. 워크플로우는 자세한 데이터 세트 선택, 구성 및 검토 경험을 제공합니다. 워크플로우에서는 구성 오류를 줄이기 위해 [데이터 세트 유형](#dataset-types), 크기, 스키마, ID, 상태 및 ID와 같은 중요한 정보를 지정할 수 있습니다. 다음은 기능에 대한 개요입니다.

* 연결을 생성할 때 롤링 데이터 보존 기간을 활성화할 수 있습니다.
* 연결에서 데이터 세트를 추가하거나 제거할 수 있습니다. (데이터 세트를 제거하면 연결에서 데이터 세트가 제거되고 연결된 모든 데이터 보기 및 기본 Analysis Workspace 프로젝트에 영향을 미칩니다.)
* 각 데이터 세트에 대해 데이터 채우기를 활성화하고 요청할 수 있습니다.
* 다른 채우기를 요청하려면 데이터 세트를 편집할 수 있습니다.
* 각 데이터 세트에 대한 기존 데이터를 가져올 수 있습니다.


>[!BEGINSHADEBOX]

데모 비디오를 보려면 ![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [데이터 원본에 연결](https://experienceleague.adobe.com/ko/docs/customer-journey-analytics-learn/tutorials/connections/connecting-customer-journey-analytics-to-data-sources-in-platform){target="_blank"}을 참조하십시오.

>[!ENDSHADEBOX]


## 사전 요구 사항

연결에 추가할 수 있는 데이터 세트의 최대 수는 100개로 제한됩니다. 혼합은 귀사에서 구매한 Customer Journey Analytics 패키지의 종류에 따라 다릅니다.

보유 중인 Customer Journey Analytics 패키지가 무엇인지 확실하지 않은 경우에는 귀사의 관리자에게 문의하십시오.

| **셀렉트** 패키지 | **파운데이션** 패키지 |
| --- | --- |
| 이벤트, 프로필, 조회 또는 요약 데이터 세트의 모든 조합, 총 100개까지 추가 | 연결당 하나의 이벤트 데이터 세트 |
|  | 연결당 최대 99개의 프로필, 조회 또는 요약 데이터 세트 |

{style="table-layout:auto"}

## 연결 만들기 {#create-connection}

다음에 대한 연결 만들기:

1. Customer Journey Analytics에서 상단 메뉴의 **[!UICONTROL 데이터 관리]**&#x200B;에서(선택 사항) **[!UICONTROL 연결]**&#x200B;을 선택합니다.
1. **[!UICONTROL 새 연결 만들기]**&#x200B;를 선택합니다.

이제 [연결의 세부 정보를 편집](#edit-a-connection)할 수 있습니다.

## 연결 편집 {#edit-connection}

연결 편집 방법은 라이선스가 부여된 Customer Journey Analytics 패키지에 따라 다릅니다.

* [Customer Journey Analytics](#customer-journey-analytics)
* [Customer Journey Analytics B2B Edition](#customer-journey-analytics-b2b-edition)

### Customer Journey Analytics

**[!UICONTROL 연결]** > **[!UICONTROL *연결 이름&#x200B;*]**&#x200B;화면에서 다음을 수행합니다.

![제목 없는 연결 설정](assets/create-conn1.png)

1. 연결 설정을 구성합니다.

   | 설정 | 설명 |
   | --- | --- |
   | **[!UICONTROL 연결 이름]** | 연결의 고유 이름을 입력합니다. |
   | **[!UICONTROL 연결 설명]** | 이 연결의 목적에 대해 설명합니다. |
   | **[!UICONTROL 태그]** | 태그를 지정하여 연결에 태그를 추가하면 해당 태그를 사용하여 이후 단계에서 연결을 검색할 수 있습니다. |
   | **[!UICONTROL 롤링 데이터 기간 활성화]** | 이 확인란이 선택되어 있으면 Customer Journey Analytics 데이터 보존을 연결 수준에서 개월(1개월, 3개월, 6개월 등) 단위의 롤링 기간으로 정의할 수 있습니다.<p>데이터 보존은 이벤트 데이터 세트 타임스탬프를 기반으로 하며 이벤트 데이터 세트에만 적용됩니다. 적용 가능한 타임스탬프가 없기 때문에 프로필 또는 조회 데이터 세트에 대한 롤링 데이터 기간 설정이 없습니다. 그러나 연결에 프로필 또는 조회 데이터 세트(하나 이상의 이벤트 데이터 세트 외에)가 포함된 경우 해당 데이터는 동일한 기간 동안 유지됩니다.<p> 주요 이점은 적용 가능하고 유용한 데이터에 대해서만 저장하거나 보고하고 더 이상 유용하지 않은 오래된 데이터를 삭제한다는 것입니다. 계약 한도 이하를 유지하고 초과 비용의 위험을 줄이는 데 도움이 됩니다.<p><ul><li>기본값(선택 해제)을 그대로 두면 Adobe Experience Platform 데이터 보존 설정이 보존 기간보다 우선 적용됩니다. Experience Platform에 25개월 분량의 데이터가 있는 경우 Customer Journey Analytics는 채우기를 통해 25개월 분량의 데이터를 받습니다. Experience Platform에서 이러한 개월 중 10개월을 삭제하면 Customer Journey Analytics는 나머지 15개월을 유지합니다.</li><li>롤링 데이터 기간을 사용하는 경우, **[!UICONTROL 개월 수 선택]**&#x200B;에서 롤링 데이터 기간을 사용하는 개월 수를 지정합니다. |
   | **[!UICONTROL 샌드박스]** | 연결을 만들 데이터 세트가 포함된 Experience Platform의 샌드박스를 선택합니다.<p>Adobe Experience Platform은 디지털 경험 애플리케이션을 개발하고 발전시키는 데 도움이 되는 단일 Platform 인스턴스를 별도의 가상 환경으로 분할하는 [샌드박스](https://experienceleague.adobe.com/ko/docs/experience-platform/sandbox/home)를 제공합니다. 샌드박스를 데이터 세트가 포함된 “데이터 사일로”로 간주할 수 있습니다. 샌드박스는 데이터 세트에 대한 액세스를 제어하는 데 사용됩니다.<p>샌드박스를 선택하면 왼쪽 레일에 해당 샌드박스에서 가져올 수 있는 모든 데이터 세트가 표시됩니다. |
   | **[!UICONTROL 데이터 세트 추가]** | 데이터 세트를 추가하려면 ![데이터 추가](/help/assets/icons/DataAdd.svg) **[!UICONTROL 데이터 세트 추가]**&#x200B;를 선택합니다. 연결에 아직 데이터 세트가 없는 경우, 데이터 세트 테이블에서 **[!UICONTROL 데이터 세트 추가]**&#x200B;를 선택할 수도 있습니다. |


   구성한 데이터 세트에 대해 데이터 세트 테이블에는 다음 열이 표시됩니다.

   | 열 | 설명 |
   |---|---|
   | **[!UICONTROL 데이터 세트 이름]** | Customer Journey Analytics으로 가져올 데이터 세트를 한 개 이상 선택하고 **[!UICONTROL 추가]**&#x200B;를 선택합니다.<p>(선택할 데이터 세트가 여러 개인 경우 데이터 세트 목록 위에 있는 데이터 세트 검색 막대를 사용하여 올바른 데이터 세트를 검색할 수 있습니다.) |
   | ![자세히](/help/assets/icons/More.svg) | 선택한 데이터 세트에 대한 컨텍스트 메뉴를 열려면 ![자세히](/help/assets/icons/More.svg)를 선택합니다. 데이터 세트 유형에 따라 다음을 선택할 수 있습니다.<ul><li>![CrossSize75](/help/assets/icons/CrossSize400.svg)  **[!UICONTROL 데이터 세트 삭제]**&#x200B;를 통해 [데이터 세트를 삭제](#delete-a-dataset)합니다.</li><li>![편집](/help/assets/icons/Edit.svg) **[!UICONTROL 데이터 세트 편집]**&#x200B;을 통해 [데이터 세트를 편집](#edit-a-dataset)합니다.</li><li>![기록](/help/assets/icons/History.svg) **[!UICONTROL 이전 채우기]**&#x200B;를 통해 [데이터 세트에 대한 이전 채우기](#past-backfills)를 표시합니다. |
   | **[!UICONTROL 마지막으로 업데이트됨]** | 이벤트 데이터 세트의 경우에만 이 설정이 Experience Platform의 이벤트 기반 스키마에서 기본 타임스탬프 필드로 자동 설정됩니다. “N/A”는 이 데이터 세트에 데이터가 없음을 의미합니다. |
   | **[!UICONTROL 레코드 수]** | Experience Platform의 데이터 세트에 대한 지난달의 총 레코드입니다. |
   | **[!UICONTROL 스키마]** | Adobe Experience Platform에서 데이터 세트를 만드는 데 사용한 [스키마](https://experienceleague.adobe.com/ko/docs/experience-platform/xdm/schema/composition)입니다. |
   | **[!UICONTROL 데이터 세트 유형]** | 이 연결에 추가한 각 데이터 세트에 대해 가져오는 데이터를 기반으로 [데이터 세트 유형](#dataset-types)을 Customer Journey Analytics에서 자동으로 설정합니다. 이벤트 데이터, 프로필 데이터 및 조회 데이터의 3가지 데이터 세트 유형이 있습니다. 데이터 세트 유형에 대한 설명은 아래 테이블을 참조하십시오. |
   | **[!UICONTROL 결합됨]** | 데이터 세트가 [연결 UI에서 결합에 대해 활성화되면](/help/stitching/use-stitching-ui.md) 값은 **[!UICONTROL true]**&#x200B;입니다. 그렇지 않으면 값이 **[!UICONTROL false]**&#x200B;입니다. [결합 절차 요청](/help/stitching//use-stitching.md)의 결과로 생성된 결합된 데이터 세트는 이 테이블에서 결합된 것으로 식별되지 않으며 기본적으로 **[!UICONTROL false]** 값을 갖습니다. |
   | **[!UICONTROL 세부 기간]** | 데이터 세트의 데이터 세부 기간입니다. 요약 데이터 세트에만 적용됩니다. |
   | **[!UICONTROL 데이터 소스 유형]** | 데이터 세트의 데이터 소스 유형입니다. 요약 데이터 세트에 해당되지 않습니다. |
   | **[!UICONTROL 개인 ID]** | 데이터 세트에 대한 개인 기반 보고를 지원하는 데 사용되는 개인 ID입니다. |
   | **[!UICONTROL 키]** | 조회 데이터 세트에 사용되는 키입니다. |
   | **[!UICONTROL 일치하는 키]** | 조회 데이터 세트에 사용되는 일치하는 키입니다. |
   | **[!UICONTROL 새 데이터 가져오기]** | 데이터 세트에 대한 새 데이터 가져오기 상태: <p>![상태 녹색](assets/status-green.svg)   **[!UICONTROL _x _켜짐]**&#x200B;새 데이터를 가져오도록 구성된 데이터 세트의 경우<p>![상태 회색](assets/status-gray.svg)   **[!UICONTROL _x 꺼짐_]** 새 데이터를 가져오지 않도록 구성된 데이터 세트의 경우. |
   | **[!UICONTROL 채우기 데이터]** | 데이터 세트의 채우기 데이터 상태.<p>![상태 빨간색](assets/status-red.svg)   **[!UICONTROL _x _채우기 실패]**&#x200B;실패한 채우기의 수에 대해,<p>![상태 빨간색](assets/status-orange.svg)   **[!UICONTROL _x _채우기 처리]**&#x200B;처리 채우기 수에 대해,<p>![상태 녹색](assets/status-green.svg)   **[!UICONTROL _x _채우기 완료]**&#x200B;완료된 채우기 수에 대해<p>![상태 회색](assets/status-gray.svg)   **[!UICONTROL _꺼짐_]** 채우기가 구성되지 않은 경우. |

   ![검색](/help/assets/icons/Search.svg) 필드를 사용하여 특정 데이터 세트를 검색할 수 있습니다.

### Customer Journey Analytics B2B Edition

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

**[!UICONTROL 연결]** > **[!UICONTROL *연결 이름&#x200B;*]**&#x200B;화면에서 다음을 수행합니다.

![제목 없는 연결 설정](assets/create-conn1-b2b.png)

1. 연결 설정을 구성합니다.

   | 설정 | 설명 |
   | --- | --- |
   | **[!UICONTROL 연결 이름]** | 연결의 고유 이름을 입력합니다. |
   | **[!UICONTROL 연결 설명]** | 이 연결의 목적에 대해 설명합니다. |
   | **[!UICONTROL 태그]** | 태그를 지정하여 연결에 태그를 추가하면 해당 태그를 사용하여 이후 단계에서 연결을 검색할 수 있습니다. |
   | **[!UICONTROL 기본 ID]** | 연결에 적합한 기본 ID를 선택합니다. <ul><li>B2C 시나리오에서 일반적으로 사용하는 개인 기반 연결의 경우, ![사용자](/help/assets/icons/User.svg) **[!UICONTROL 개인]**&#x200B;입니다.</li><li> B2B 시나리오에서 일반적으로 사용하는 계정 기반 연결을 위한 ![Building](/help/assets/icons/Building.svg) **[!UICONTROL 계정]**&#x200B;입니다.</li></ul>연결에 데이터 세트를 하나 이상 추가하는 즉시 기본 ID를 더 이상 변경할 수 없습니다. <br/>기본 ID를 선택하면 연결의 개인 기반 또는 계정 기반 여부가 정의됩니다. 연결 기반은 특정 데이터 세트 유형에 사용할 수 있는 [설정](#dataset-settings)을 결정합니다. |
   | **[!UICONTROL 선택 가능한 컨테이너]** | ![Building](/help/assets/icons/Building.svg) **[!UICONTROL 계정]**&#x200B;을 **[!UICONTROL 기본 ID]**&#x200B;로 선택한 경우, 선택 가능한 컨테이너를 선택합니다.<ul><li>**[!UICONTROL 글로벌 계정]**: 연결에서 글로벌 계정의 구성을 활성화합니다.</li><li>**[!UICONTROL 기회]**: 연결에서 기회의 구성을 활성화합니다.</li><li>**[!UICONTROL 구매 그룹]**: 연결에서 구매 그룹의 구성을 활성화합니다.</li><ul> |
   | **[!UICONTROL 샌드박스]** | 연결을 만들 데이터 세트가 포함된 Experience Platform의 샌드박스를 선택합니다.<p>Adobe Experience Platform은 디지털 경험 애플리케이션을 개발하고 발전시키는 데 도움이 되는 단일 Platform 인스턴스를 별도의 가상 환경으로 분할하는 [샌드박스](https://experienceleague.adobe.com/ko/docs/experience-platform/sandbox/home)를 제공합니다. 샌드박스를 데이터 세트가 포함된 “데이터 사일로”로 간주할 수 있습니다. 샌드박스는 데이터 세트에 대한 액세스를 제어하는 데 사용됩니다.<p>샌드박스를 선택하면 왼쪽 레일에 해당 샌드박스에서 가져올 수 있는 모든 데이터 세트가 표시됩니다. |
   | **[!UICONTROL 롤링 데이터 기간 활성화]** | 이 확인란이 선택되어 있으면 Customer Journey Analytics 데이터 보존을 연결 수준에서 개월(1개월, 3개월, 6개월 등) 단위의 롤링 기간으로 정의할 수 있습니다.<p>데이터 보존은 이벤트 데이터 세트 타임스탬프를 기반으로 하며 이벤트 데이터 세트에만 적용됩니다. 적용 가능한 타임스탬프가 없기 때문에 프로필 또는 조회 데이터 세트에 대한 롤링 데이터 기간 설정이 없습니다. 그러나 연결에 프로필 또는 조회 데이터 세트(하나 이상의 이벤트 데이터 세트 외에)가 포함된 경우 해당 데이터는 동일한 기간 동안 유지됩니다.<p> 주요 이점은 적용 가능하고 유용한 데이터에 대해서만 저장하거나 보고하고 더 이상 유용하지 않은 오래된 데이터를 삭제한다는 것입니다. 계약 한도 이하를 유지하고 초과 비용의 위험을 줄이는 데 도움이 됩니다.<p><ul><li>기본값(선택 해제)을 그대로 두면 Adobe Experience Platform 데이터 보존 설정이 보존 기간보다 우선 적용됩니다. Experience Platform에 25개월 분량의 데이터가 있는 경우 Customer Journey Analytics는 채우기를 통해 25개월 분량의 데이터를 받습니다. Platform에서 이러한 개월 중 10개월을 삭제하면 Customer Journey Analytics는 나머지 15개월을 유지합니다.</li><li>롤링 데이터 기간을 사용하는 경우, **[!UICONTROL 개월 수 선택]**&#x200B;에서 롤링 데이터 기간을 사용하는 개월 수를 지정합니다. |
   | **[!UICONTROL 데이터 세트 추가]** | [데이터 세트를 추가](#add-datasets)하려면 ![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL 데이터 세트 추가]**&#x200B;를 선택합니다. 연결에 아직 데이터 세트가 없는 경우, 데이터 세트 테이블에서 **[!UICONTROL 데이터 세트 추가]**&#x200B;를 선택할 수도 있습니다. |


   구성한 데이터 세트에 대해 데이터 세트 테이블에는 다음 열이 표시됩니다.

   | 열 | 설명 |
   |---|---|
   | **[!UICONTROL 데이터 세트 이름]** | Customer Journey Analytics으로 가져올 데이터 세트를 한 개 이상 선택하고 **[!UICONTROL 추가]**&#x200B;를 선택합니다.<p>(선택할 데이터 세트가 여러 개인 경우 데이터 세트 목록 위에 있는 데이터 세트 검색 막대를 사용하여 올바른 데이터 세트를 검색할 수 있습니다.) |
   | ![자세히](/help/assets/icons/More.svg) | 선택한 데이터 세트에 대한 컨텍스트 메뉴를 열려면 ![자세히](/help/assets/icons/More.svg)를 선택합니다. 데이터 세트 유형에 따라 다음을 선택할 수 있습니다.<ul><li>![CrossSize75](/help/assets/icons/CrossSize400.svg)  **[!UICONTROL 데이터 세트 삭제]**&#x200B;를 통해 [데이터 세트를 삭제](#delete-a-dataset)합니다.</li><li>![편집](/help/assets/icons/Edit.svg) **[!UICONTROL 데이터 세트 편집]**&#x200B;을 통해 [데이터 세트를 편집](#edit-a-dataset)합니다.</li><li>![기록](/help/assets/icons/History.svg) **[!UICONTROL 이전 채우기]**&#x200B;를 통해 [데이터 세트에 대한 이전 채우기](#past-backfills)를 표시합니다. |
   | **[!UICONTROL 마지막으로 업데이트됨]** | 이벤트 데이터 세트의 경우에만 이 설정이 Experience Platform의 이벤트 기반 스키마에서 기본 타임스탬프 필드로 자동 설정됩니다. “N/A”는 이 데이터 세트에 데이터가 없음을 의미합니다. |
   | **[!UICONTROL 레코드 수]** | Experience Platform의 데이터 세트에 대한 지난달의 총 레코드입니다. |
   | **[!UICONTROL 스키마]** | Adobe Experience Platform에서 데이터 세트를 만드는 데 사용한 [스키마](https://experienceleague.adobe.com/ko/docs/experience-platform/xdm/schema/composition)입니다. |
   | **[!UICONTROL 데이터 세트 유형]** | 이 연결에 추가한 각 데이터 세트에 대해 가져오는 데이터를 기반으로 [데이터 세트 유형](#dataset-types)을 Customer Journey Analytics에서 자동으로 설정합니다. |
   | **[!UICONTROL 세부 기간]** | 데이터 세트의 데이터 세부 기간입니다. 요약 데이터 세트에만 적용됩니다. |
   | **[!UICONTROL 데이터 소스 유형]** | 데이터 세트의 데이터 소스 유형입니다. 요약 데이터 세트에 해당되지 않습니다. |
   | **[!UICONTROL 계정 ID]** | (계정 기반 연결에만 표시됨) 데이터 세트에 대한 계정 기반 보고를 지원하는 데 사용되는 계정 ID입니다. |
   | **[!UICONTROL 글로벌 계정 ID]** | (계정 기반 연결에만 표시됨) 데이터 세트에 대한 계정 기반 보고를 지원하는 데 사용되는 글로벌 계정 ID입니다. |
   | **[!UICONTROL 구매 그룹 ID]** | (계정 기반 연결에서만 표시됨) 구매 그룹 데이터를 조회하는 데 사용되는 구매 그룹 ID입니다. |
   | **[!UICONTROL 기회 ID]** | (계정 기반 연결에만 표시됨) 기회 데이터를 조회하는 데 사용되는 기회 ID입니다. |
   | **[!UICONTROL 개인 ID]** | 데이터 세트에 대한 개인 기반 보고를 지원하는 데 사용되는 개인 ID입니다. |
   | **[!UICONTROL 키]** | 조회 데이터 세트에 사용되는 키입니다. |
   | **[!UICONTROL 일치하는 키]** | 조회 데이터 세트에 사용되는 일치하는 키입니다. |
   | **[!UICONTROL 새 데이터 가져오기]** | 데이터 세트에 대한 새 데이터 가져오기 상태: <p>![상태 녹색](assets/status-green.svg)   **[!UICONTROL _x _켜짐]**&#x200B;새 데이터를 가져오도록 구성된 데이터 세트의 경우<p>![상태 회색](assets/status-gray.svg)   **[!UICONTROL _x 꺼짐_]** 새 데이터를 가져오지 않도록 구성된 데이터 세트의 경우. |
   | **[!UICONTROL 채우기 데이터]** | 데이터 세트의 채우기 데이터 상태.<p>![상태 빨간색](assets/status-red.svg)   **[!UICONTROL _x _채우기 실패]**&#x200B;실패한 채우기의 수에 대해,<p>![상태 빨간색](assets/status-orange.svg)   **[!UICONTROL _x _채우기 처리]**&#x200B;처리 채우기 수에 대해,<p>![상태 녹색](assets/status-green.svg)   **[!UICONTROL _x _채우기 완료]**&#x200B;완료된 채우기 수에 대해<p>![상태 회색](assets/status-gray.svg)   **[!UICONTROL _꺼짐_]** 채우기가 구성되지 않은 경우. |

   ![검색](/help/assets/icons/Search.svg) 필드를 사용하여 특정 데이터 세트를 검색할 수 있습니다.

## 데이터 세트 {#datasets}

연결 워크플로의 일부로 [하나 이상의 데이터 세트를 추가](#add-datasets)하거나 [기존 데이터 세트를 편집](#edit-a-dataset)합니다.

>[!NOTE]
>
>날짜 및 날짜-시간 필드에 대한 1900년 이전 값은 수집하기 전에 `null`(으)로 대체됩니다.1900년 이전의 타임스탬프가 있는 이벤트 또는 요약 데이터 집합의 <br/>행이 삭제됩니다.


{{relational-model-based}}


>[!CONTEXTUALHELP]
>id="cja_connection_primaryid"
>title="기본 ID"
>abstract="연결에 적합한 기본 ID 선택: B2C 시나리오 사용자. B2B 시나리오에 대한 계정."

>[!CONTEXTUALHELP]
>id="cja_connection_optionalcontainers"
>title="선택 가능한 컨테이너"
>abstract="추가 컨테이너를 선택하십시오.<br/><br/>**[!UICONTROL 글로벌 계정&#x200B;]**: 연결에서 글로벌 계정의 구성을 활성화합니다.<br/>**[!UICONTROL 기회]**: 연결에서 기회의 구성을 활성화합니다.<br/>**[!UICONTROL 구매 그룹&#x200B;]**: 연결에서 구매 그룹의 구성을 활성화합니다."

>[!CONTEXTUALHELP]
>id="cja_connection_accountid"
>title="계정 ID"
>abstract="Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 비 ID 또는 비개인 ID 필드에서 계정 ID를 선택합니다. 포함된 값은 개인-계정 데이터 세트에서 관련 계정 ID 정보를 사용할 수 없을 때마다 행 수준에서 고유한 계정 ID로 사용됩니다."

>[!CONTEXTUALHELP]
>id="cja_connection_accountfield"
>title="계정 필드"
>abstract="계정 ID(계정의 고유 식별자)를 나타내는 필드를 선택합니다."

>[!CONTEXTUALHELP]
>id="cja_connection_globalaccountid"
>title="글로벌 계정 ID"
>abstract="Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 ID에서 글로벌 계정 ID(글로벌 계정에 대한 고유 식별자)를 선택합니다."

>[!CONTEXTUALHELP]
>id="cja_connection_opportunityid"
>title="기회 ID"
>abstract="Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 ID에서 기회 ID(기회에 대한 고유 식별자)를 선택합니다."

>[!CONTEXTUALHELP]
>id="cja_connection_buyinggroupid"
>title="구매 그룹 ID"
>abstract="Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 ID 중에서 구매 그룹 ID(구매 그룹에 대한 고유 식별자)를 선택합니다."

>[!CONTEXTUALHELP]
>id="cja_connection_personid"
>title="개인 ID"
>abstract="Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 ID에서 개인 ID(개인에 대한 고유 식별자)를 선택합니다."

>[!CONTEXTUALHELP]
>id="cja_connection_matchingkey"
>title="일치하는 키"
>abstract="이벤트 데이터 세트 중 하나와 조인할 필드를 선택합니다. 이 목록이 비어 있다면 이벤트 데이터 세트를 추가하거나 구성하지 않았을 가능성이 높습니다."

>[!CONTEXTUALHELP]
>id="cja_connection_importnewdata"
>title="새 데이터 가져오기"
>abstract="Experience Platform 데이터 세트에서 추가되는 모든 새 배치는 이 연결에서 자동으로 추가되며 분석용으로 사용할 수 있게 됩니다."

>[!CONTEXTUALHELP]
>id="cja_connection_datasetbackfill"
>title="데이터 세트 다시 채우기"
>abstract="이 옵션은 연결에서 이 데이터 세트에 대한 Experience Platform의 기존(내역) 데이터를 채웁니다."

>[!CONTEXTUALHELP]
>id="cja_connection_transformdataset"
>title="데이터 세트 변환"
>abstract="이 옵션은 B2B 시나리오에서 개인 기반의 조회에 사용할 수 있도록 데이터 세트를 변환합니다. 활성화되고 나면 데이터 세트의 변환은 되돌릴 수 없습니다."

>[!CONTEXTUALHELP]
>id="cja_connection_connectionmap"
>title="연결 맵"
>abstract="연결 맵은 이벤트, 사용자, 계정 및 관련 조회 데이터 세트(기회, 캠페인 멤버 등) 간의 관계를 시각화합니다."

>[!CONTEXTUALHELP]
>id="connection_primaryid"
>title="기본 ID"
>abstract="연결에 적합한 기본 ID 선택: B2C 시나리오 사용자. B2B 시나리오에 대한 계정."

>[!CONTEXTUALHELP]
>id="connection_optionalcontainers"
>title="선택 가능한 컨테이너"
>abstract="추가 컨테이너를 선택하십시오.<br/><br/>**[!UICONTROL 글로벌 계정&#x200B;]**: 연결에서 글로벌 계정의 구성을 활성화합니다.<br/>**[!UICONTROL 기회]**: 연결에서 기회의 구성을 활성화합니다.<br/>**[!UICONTROL 구매 그룹&#x200B;]**: 연결에서 구매 그룹의 구성을 활성화합니다."

>[!CONTEXTUALHELP]
>id="connection_personid"
>title="개인 ID"
>abstract="Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 ID에서 개인 ID를 선택합니다."

>[!CONTEXTUALHELP]
>id="connection_accountid"
>title="계정 ID"
>abstract="Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 ID에서 계정 ID(계정에 대한 고유 식별자)를 선택합니다."

>[!CONTEXTUALHELP]
>id="connection_b2bstitching_personid"
>title="영구 개인 ID"
>abstract="ECID가 포함된 필드와 같이 모든 이벤트에서 사용할 수 있는 ID 또는 identityMap 유형 필드를 선택합니다. 이들 식별자는 이전에 구성된 개인 식별자 네임스페이스에서 개인 ID로 상위 처리됩니다."

>[!CONTEXTUALHELP]
>id="connection_b2bstitching_accountid"
>title="계정 ID"
>abstract="필요한 경우 XDM 스키마에 정의된 사용 가능한 비 ID 또는 비개인 ID 필드에서 계정 ID를 선택합니다. 포함된 값은 개인-계정 데이터 세트에서 관련 계정 ID 정보를 사용할 수 없을 때마다 행 수준에서 고유한 계정 ID로 사용됩니다."

>[!CONTEXTUALHELP]
>id="connection_accountfield"
>title="계정 필드"
>abstract="계정 ID(계정의 고유 식별자)를 나타내는 필드를 선택합니다."

>[!CONTEXTUALHELP]
>id="connection_globalaccountid"
>title="글로벌 계정 ID"
>abstract="Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 ID에서 글로벌 계정 ID(글로벌 계정에 대한 고유 식별자)를 선택합니다."

>[!CONTEXTUALHELP]
>id="connection_opportunityid"
>title="기회 ID"
>abstract="Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 ID에서 기회 ID(기회에 대한 고유 식별자)를 선택합니다."

>[!CONTEXTUALHELP]
>id="connection_buyinggroupid"
>title="구매 그룹 ID"
>abstract="Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 ID 중에서 구매 그룹 ID(구매 그룹에 대한 고유 식별자)를 선택합니다."

>[!CONTEXTUALHELP]
>id="connection_matchingkey"
>title="일치하는 키"
>abstract="이벤트 데이터 세트 중 하나와 조인할 필드를 선택합니다. 이 목록이 비어 있다면 이벤트 데이터 세트를 추가하거나 구성하지 않았을 가능성이 높습니다."

>[!CONTEXTUALHELP]
>id="connection_matchingkeytype"
>title="키 유형 일치"
>abstract="필드로 일치 또는 컨테이너로 일치를 기준으로 연결 방법을 선택합니다.<br/><br/>**[!UICONTROL 필드로 일치&#x200B;]**: 이벤트 데이터 세트 중 하나와 연결할 필드를 선택합니다. 이 목록이 비어 있다면 이벤트 데이터 세트를 추가하거나 구성하지 않았을 가능성이 높습니다.<br/>**[!UICONTROL 컨테이너로 일치]**: 이벤트 데이터 세트 중 하나와 연결할 컨테이너를 선택합니다."

>[!CONTEXTUALHELP]
>id="connection_importnewdata"
>title="새 데이터 가져오기"
>abstract="Experience Platform 데이터 세트에서 추가되는 모든 새 배치는 이 연결에서 자동으로 추가되며 분석용으로 사용할 수 있게 됩니다."

>[!CONTEXTUALHELP]
>id="connection_datasetbackfill"
>title="데이터 세트 다시 채우기"
>abstract="이 옵션은 연결에서 이 데이터 세트에 대한 Experience Platform의 기존(내역) 데이터를 채웁니다."

>[!CONTEXTUALHELP]
>id="connection_transformdataset"
>title="데이터 세트 변환"
>abstract="이 옵션은 B2B 시나리오에서 개인 기반의 조회에 사용할 수 있도록 데이터 세트를 변환합니다. 활성화되고 나면 데이터 세트의 변환은 되돌릴 수 없습니다."

>[!CONTEXTUALHELP]
>id="connection_connectionmap"
>title="연결 맵"
>abstract="연결 맵은 이벤트, 사용자, 계정 및 관련 조회 데이터 세트(기회, 캠페인 멤버 등) 간의 관계를 시각화합니다."

>[!CONTEXTUALHELP]
>id="connection_stitching_enable"
>title="ID 결합 활성화"
>abstract="크로스 채널 분석을 위해 이 이벤트 데이터 세트를 향상시키려면 ID 결합을 활성화하십시오."
>additional-url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/stitching/overview" text="결합 개요"

>[!CONTEXTUALHELP]
>id="connection_stitching_dialog"
>title="ID 결합"
>abstract="ID 결합은 데이터 세트 또는 ID 그래프에서 사용자 ID 정보를 도출합니다. 이 프로세스에는 인증된 세션과 인증되지 않은 세션의 사용자 데이터를 병합하는 작업이 포함될 수 있습니다.<br/><br/>해당 법률 및 규정을 준수할 책임은 사용자에게 있습니다. 이 규정에는 데이터 세트에서 병합을 활성화하기 전에 필요한 최종 사용자 권한을 얻는 것이 포함됩니다."
>additional-url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/stitching/overview" text="결합 개요"

>[!CONTEXTUALHELP]
>id="connection_persistentid"
>title="영구 ID"
>abstract="사용 가능한 ID에서 영구 ID를 선택합니다. 영구 ID는 이벤트 데이터 세트의 모든 이벤트에서 사용할 수 있는 식별자입니다."
>additional-url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/stitching/overview" text="결합 개요"

>[!CONTEXTUALHELP]
>id="connection_lookbackwindow"
>title="재생 창"
>abstract="결합에 사용할 재생 창의 적절한 기간을 선택하십시오."
>additional-url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/stitching/overview" text="결합 개요"

>[!CONTEXTUALHELP]
>id="connection_namespace_map"
>title="네임스페이스 ID 맵"
>abstract="ID 맵에서 식별자를 선택하는 데 사용할 네임스페이스를 선택합니다."
>additional-url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/stitching/overview" text="결합 개요"

>[!CONTEXTUALHELP]
>id="connection_namespace_graph"
>title="네임스페이스 ID 그래프"
>abstract="ID 그래프에서 식별자를 선택하는 데 사용할 네임스페이스를 선택합니다."
>additional-url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/stitching/overview" text="결합 개요"


### 데이터 세트 유형 {#dataset-types}

이 연결에 추가한 각 데이터 세트에 대해 가져오는 데이터를 기반으로 데이터 세트 유형을 [!UICONTROL Customer Journey Analytics]에서 자동으로 설정합니다.

>[!IMPORTANT]
>
>하나 이상의 이벤트 또는 요약 데이터 세트(표준 또는 유형 애드 혹 또는 관계형)를 연결에 추가합니다.

데이터 세트 유형에는 각각 해당 XDM 기반 스키마를 기반으로 하는 [!UICONTROL 이벤트] 데이터, [!UICONTROL 프로필] 데이터, [!UICONTROL 조회] 데이터 및 [!UICONTROL 요약] 데이터가 있습니다.

| 데이터 세트 유형 | 설명 | 타임스탬프 | 스키마 | 개인 ID <br/> 계정 ID([!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}) |
|---|---|---|---|---|
| **[!UICONTROL 이벤트]** | 시간으로 이벤트를 나타내는 데이터입니다. 예를 들어 웹 방문, 상호 작용, 거래, POS 데이터, 설문 조사 데이터, 광고 노출 횟수 데이터 등이 있습니다. 이 데이터는 고객 ID나 쿠키 ID와 타임스탬프가 있는 일반적인 클릭스트림 데이터일 수 있습니다. 이벤트 데이터를 사용하면 개인 ID로 사용되는 ID를 유연하게 사용할 수 있습니다. | [!UICONTROL Experience Platform]의 이벤트 기반 스키마에서 기본 타임스탬프 필드로 설정합니다. | *시계열* 동작이 있는 XDM 클래스를 기반으로 하는 모든 기본 제공 스키마 또는 사용자 정의 스키마입니다. 예를 들면 *XDM 경험 이벤트* 또는 *XDM 결정 이벤트*&#x200B;가 해당됩니다. | 포함하고자 하는 개인 ID 또는 계정 ID([!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"})을 선택할 수 있습니다. Experience Platform에 정의된 각 데이터 세트 스키마에는 ID 네임스페이스에 정의되고 연결된 하나 이상의 ID 세트가 있을 수 있습니다. 이러한 ID는 개인 ID 또는 계정 ID([!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"})로 사용할 수 있습니다. 예를 들면 쿠키 ID, 결합된 ID, 사용자 ID, 추적 코드, 계정 ID [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} 등이 있습니다. |
| **[!UICONTROL 조회]** | 프로필, 조회 및 이벤트 데이터 세트(후자의 경우 항상 지원됨) 등 모든 데이터 세트 유형 내의 필드 조회로 데이터세트를 추가할 수 있습니다. 이 추가 기능은 B2B 등 복잡한 데이터 모델을 지원하는 Customer Journey Analytics의 기능을 확장합니다. 이 데이터는 이벤트, 프로필 또는 조회 데이터에 있는 값이나 키를 찾는 데 사용됩니다. 최대 3개 조회 수준을 추가할 수 있습니다. 예를 들어 이벤트 데이터의 숫자 ID를 제품 이름에 매핑하는 조회 데이터를 업로드할 수 있습니다. 사례에 대해서는 [B2B 예시](/help/use-cases/b2b/example.md)를 참조하십시오. <br/><br/>**참고**: <ul><li>[파생 필드](/help/data-views/derived-fields/derived-fields.md)은(는) 연결 내에서 조회에 대해 일치하는 키로 사용할 수 없습니다.</li><li>[고객 관리 키](/help/privacy/cmk.md) 및 [임시 데이터 세트](#ad-hoc-dataset)에 대해서는 대량 조회가 지원되지 않습니다.</li></ul> | 해당 사항 없음 | *XDM 개별 프로필* 클래스를 제외하고, *레코드* 동작이 있는 XDM 클래스를 기반으로 한 모든 기본 제공 스키마 또는 사용자 정의 스키마입니다. | 해당 사항 없음 |
| **[!UICONTROL 프로필]** | [!UICONTROL 이벤트] 데이터에서 계정, 개인, 사용자 또는 고객에 적용되는 데이터. 예를 들어 고객에 대한 CRM 데이터를 업로드할 수 있습니다. | 해당 사항 없음 | *XDM 개인 프로필* 클래스를 기반으로 하는 모든 기본 제공 또는 사용자 정의 스키마입니다. | 포함하고자 하는 개인 ID/계정 ID([!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"})을 선택할 수 있습니다. [!DNL Experience Platform]에 정의된 각 데이터 세트(요약 데이터 세트 제외)에는 하나 이상의 개인 ID 또는 계정 ID([!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"})가 정의되어 있습니다. 예를 들어 쿠키 ID, 결합된 ID, 사용자 ID, 추적 코드, 계정 ID 등이 있습니다.<br>![개인 ID &#x200B;](assets/person-id.png)**참고**: ID가 다른 데이터 세트가 포함된 연결을 만들면 이러한 내용이 보고에 반영됩니다. 데이터 세트를 병합하려면 동일한 개인 ID 또는 계정 ID([!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"})를 사용해야 합니다. |
| **요약** | 개별 개인 ID와 관련이 없는 시계열 데이터입니다. 요약 데이터는 예를 들어 캠페인과 같이 다른 집계 수준의 집계 데이터를 나타냅니다. 이 데이터를 Customer Journey Analytics에 활용해 다양한 사용 사례를 지원할 수 있습니다. 자세한 내용은 [요약 데이터](/help/data-views/summary-data.md)를 참조하십시오. | Experience Platform의 이벤트 기반 요약 지표 스키마에서 기본 타임스탬프 필드로 자동 설정됩니다. 시간별 또는 일별 세부 기간만 지원됩니다. | *XDM 요약 지표* 클래스를 기반으로 하는 모든 기본 제공 또는 사용자 정의 스키마. | 해당 사항 없음 |

또는 위에 나열된 데이터 세트 유형은 일반 XDM 기반 스키마 대신 애드 혹이나 관계형 스키마를 기반으로 할 수 있습니다.

| 데이터 세트 유형 | 설명 | 타임스탬프 | 스키마 | 개인 ID |
|---|---|---|---|---|
| **[!UICONTROL 애드 혹]** | 단일 데이터 세트에서만 사용할 수 있도록 네임스페이스가 지정된 필드가 있는 [애드 혹 스키마](https://experienceleague.adobe.com/ko/docs/experience-platform/xdm/api/ad-hoc)를 기반으로 하는 애드 혹 데이터입니다. | 애드 혹 데이터 세트에 대해 선택한 데이터 세트 유형에 따라 다릅니다. | *애드 혹* 동작을 기반으로 하는 클래스를 기반으로 하는 모든 애드 혹 스키마 | 애드 혹 데이터 세트에 대해 선택한 데이터 세트 유형에 따라 다릅니다. |
| **[!UICONTROL 관계]** | 관계형 스키마를 기반으로 하는 관계형 데이터입니다. | 관계형 데이터 세트에 대해 선택한 데이터 세트 유형에 따라 다릅니다. | 모든 관계형 스키마입니다. | 관계형 데이터 세트에 대해 선택한 데이터 세트 유형에 따라 다릅니다. |

{{relational-dataset-important}}

### 데이터 세트 추가

연결을 만들거나 편집할 때 하나 이상의 Experience Platform 데이터 세트를 추가할 수 있습니다.

#### 사용자 기반 연결용

1. **[!UICONTROL 연결]** > **[!UICONTROL _연결 이름_]** 인터페이스에서 ![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL 데이터 세트 추가]**&#x200B;를 선택합니다.

1. ➊ **[!UICONTROL 데이터 세트 선택]** 단계에서는 Experience Platform 데이터 세트의 목록이 표시됩니다.

   ![데이터 세트 선택](assets/select-datasets.png)

   각 데이터 세트에 대해 목록에는 다음이 표시됩니다.

   | 열 | 설명 |
   |---|---|
   | **[!UICONTROL 데이터 세트]** | 데이터 세트의 이름입니다. 이름을 선택하면 Experience Platform의 데이터 세트로 이동합니다. 데이터 집합에 대한 자세한 정보가 포함된 팝업을 표시하려면 ![InfoOutline](/help/assets/icons/InfoOutline.svg)을(를) 선택하십시오. **[!UICONTROL 플랫폼에서 편집]**&#x200B;을 선택하면 Experience Platform에서 바로 데이터 세트를 편집할 수 있습니다. |
   | **[!UICONTROL 데이터 세트 유형]** | 데이터 세트 유형: [이벤트](#event-dataset), [프로필](#profile-dataset), [조회](#lookup-dataset), [요약](#summary-dataset), [임시](#ad-hoc-dataset) 또는 [관계형](#relational-dataset) |
   | **[!UICONTROL 레코드 수]** | Experience Platform의 데이터 세트에 대한 지난달의 총 레코드입니다. |
   | **[!UICONTROL 스키마]** | 데이터 세트의 스키마입니다. 이름을 선택하면 Experience Platform의 스키마로 이동합니다. |
   | **[!UICONTROL 마지막 배치]** | Experience Platform에서 수집된 마지막 배치의 상태입니다. 더 자세한 내용은 [배치 상태](https://experienceleague.adobe.com/ko/docs/experience-platform/ingestion/batch/troubleshooting#batch-states)를 참조하시기 바랍니다. |
   | **[!UICONTROL 데이터 세트 ID]** | 데이터 세트의 ID입니다. |
   | **[!UICONTROL 마지막으로 업데이트됨]** | 데이터 세트가 마지막으로 업데이트된 타임스탬프입니다. |

   * 데이터 세트 목록에 표시되는 열을 변경하려면 ![ColumnSetting](/help/assets/icons/ColumnSetting.svg)을(를) 선택하고 [!UICONTROL 테이블 사용자 지정] 대화 상자에 표시할 열을 선택하십시오.
   * 특정 데이터 세트를 검색하려면 ![검색](/help/assets/icons/Search.svg) 검색 필드를 사용합니다.
   * 선택한 데이터 집합을 표시하거나 숨기려면 ![SelectBoxAll](/help/assets/icons/SelectBoxAll.svg) **[!UICONTROL 선택한 항목 숨기기]** 또는 **[!UICONTROL 선택한 항목 표시]**&#x200B;를 선택합니다.
   * 선택한 데이터 세트 목록에서 데이터 세트를 제거하려면 ![닫기](/help/assets/icons2/Close.svg)를 사용합니다. 선택한 데이터 세트를 모두 제거하려면 **[!UICONTROL 모두 지우기]**&#x200B;를 선택합니다.
   * 데이터 세트에 대한 세부 정보를 표시하려면 ![InfoOutline](/help/assets/icons/InfoOutline.svg)을 선택합니다.


1. 하나 이상의 데이터 세트를 선택하고 **[!UICONTROL 다음]**&#x200B;을 선택합니다. 하나 이상의 이벤트 또는 요약 데이터 세트가 연결의 일부가 되어야 합니다.

1. **[!UICONTROL 데이터 세트 추가]** 대화 상자의 ➋ **[!UICONTROL 데이터 세트 설정]** 단계에서 [선택한 데이터 세트 각각의 설정](#dataset-settings)을 하나씩 구성합니다.

   ![Add datasets](assets/add-dataset.png)

   * 연결에서 데이터 집합을 제거하려면 ![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**&#x200B;을(를) 선택하십시오.
   * 뒤로 돌아가려면 **[!UICONTROL 뒤로]**&#x200B;를 선택하세요.
   * 연결에 데이터 세트 추가를 취소하려면 **[!UICONTROL 취소]**&#x200B;를 선택하십시오.

1. 계속하려면 선택한 데이터 세트에 필요한 모든 설정을 지정해야 합니다. 필수 입력이 누락된 경우 해당 필수 입력이 누락된 특정 유형의 데이터 세트 수를 나타내는 빨간색 숫자가 표시됩니다. ![AlertRed](/help/assets/icons/AlertRed.svg) 및 빨간색 설명은 입력 또는 선택한 값이 없는 필수 필드를 식별합니다. 모든 데이터 세트에 대한 모든 필수 설정을 구성했으면 **[!UICONTROL 다음]**&#x200B;을 선택합니다.
1. ❸ **[!UICONTROL 데이터 세트 미리 보기]**&#x200B;에서는 최근에 수집된 데이터의 간단한 데이터 집합을 기반으로 하는 각 데이터 세트에 대한 미리 보기를 볼 수 있습니다.

   ![연결의 일부로 데이터 세트를 추가하는 동안 데이터 세트 미리 보기](/help/connections/assets/add-dataset-preview.png)

   * 테이블의 각 열에 대한 네임스페이스를 표시하려면 **[!UICONTROL 열 네임스페이스 표시]**&#x200B;를 사용하도록 설정하십시오.
   * 샘플 데이터를 검색하려면 ![검색](/help/assets/icons/Search.svg)을 사용하십시오.
   * 표시할 열을 구성하려면 ![ColumnSetting](/help/assets/icons/ColumnSetting.svg)을 선택합니다. <br/>테이블 사용자 지정&#x200B;**대화 상자에서:**
     1. 테이블에 표시할 열을 선택합니다.
     1. **[!UICONTROL 적용]**&#x200B;을 선택하여 선택 항목을 적용하거나 **[!UICONTROL 취소]**&#x200B;을 선택하여 선택 항목을 취소합니다.
   * 배열 또는 개체 데이터가 포함된 열의 데이터를 표시하려면 **[!UICONTROL 값]**&#x200B;을(를) 선택하십시오.

   **[!UICONTROL 데이터 집합 정보]** 창에는 데이터 집합에 대한 세부 정보가 표시됩니다. **[!UICONTROL 스키마]** 또는 **[!UICONTROL 데이터 세트]**&#x200B;의 값을 선택하여 새 브라우저 탭에서 Experience Platform의 관련 인터페이스를 엽니다.

   * 연결에서 데이터 집합을 제거하려면 ![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**&#x200B;을(를) 선택하십시오.
   * 뒤로 돌아가려면 **[!UICONTROL 뒤로]**&#x200B;를 선택하세요.
   * 연결에 데이터 세트 추가를 취소하려면 **[!UICONTROL 취소]**&#x200B;를 선택하십시오.


1. 구성된 데이터 세트를 연결에 추가하려면 **[!UICONTROL 데이터 세트 추가]**&#x200B;를 선택합니다.



#### 계정 기반 연결용

연결을 만들거나 편집할 때 하나 이상의 Experience Platform 데이터 세트를 추가할 수 있습니다.


1. **[!UICONTROL 연결]** > **[!UICONTROL _연결 이름_]** 인터페이스에서 ![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL 데이터 세트 추가]**&#x200B;를 선택합니다.

1. ➊ **[!UICONTROL 데이터 세트 선택]** 단계에서는 Experience Platform 데이터 세트의 목록이 표시됩니다.

   ![데이터 세트 선택](assets/select-datasets.png)

   각 데이터 세트에 대해 목록에는 다음이 표시됩니다.

   | 열 | 설명 |
   |---|---|
   | **[!UICONTROL 데이터 세트]** | 데이터 세트의 이름입니다. 이름을 선택하면 Experience Platform의 데이터 세트로 이동합니다. 데이터 세트에 대한 더 자세한 내용이 포함된 팝업이 표시되도록 하려면 ![정보](/help/assets/icons/InfoOutline.svg)를 선택합니다. **[!UICONTROL 플랫폼에서 편집]**&#x200B;을 선택하면 Experience Platform에서 바로 데이터 세트를 편집할 수 있습니다. |
   | **[!UICONTROL 데이터 세트 유형]** | 데이터 세트 유형: [이벤트](#event-dataset), [프로필](#profile-dataset), [조회](#lookup-dataset), [요약](#summary-dataset), [임시](#ad-hoc-dataset) 또는 [관계형](#relational-dataset) |
   | **[!UICONTROL 레코드 수]** | Experience Platform의 데이터 세트에 대한 지난달의 총 레코드입니다. |
   | **[!UICONTROL 스키마]** | 데이터 세트의 스키마입니다. 이름을 선택하면 Experience Platform의 스키마로 이동합니다. |
   | **[!UICONTROL 마지막 배치]** | Experience Platform에서 수집된 마지막 배치의 상태입니다. 더 자세한 내용은 [배치 상태](https://experienceleague.adobe.com/ko/docs/experience-platform/ingestion/batch/troubleshooting#batch-states)를 참조하시기 바랍니다. |
   | **[!UICONTROL 데이터 세트 ID]** | 데이터 세트의 ID입니다. |
   | **[!UICONTROL 마지막으로 업데이트됨]** | 데이터 세트가 마지막으로 업데이트된 타임스탬프입니다. |

   * 데이터 세트 목록에 표시되는 열을 변경하려면 ![열 설정](/help/assets/icons/ColumnSetting.svg)을 선택한 다음 [!UICONTROL 테이블 맞춤화] 대화 상자에 표시할 열을 선택합니다.
   * 특정 데이터 세트를 검색하려면 ![검색](/help/assets/icons/Search.svg) 검색 필드를 사용합니다.
   * 선택한 데이터 세트 표시 또는 숨기기 간 전환하려면 ![선택](/help/assets/icons/SelectBoxAll.svg)**[!UICONTROL 선택 항목 숨기기]** 또는 **[!UICONTROL 선택 항목 표시]**&#x200B;를 선택합니다.
   * 선택한 데이터 세트 목록에서 데이터 세트를 제거하려면 ![닫기](/help/assets/icons/Close.svg)를 사용합니다. 선택한 데이터 세트를 모두 제거하려면 **[!UICONTROL 모두 지우기]**&#x200B;를 선택합니다.
   * 데이터 세트에 대한 세부 정보를 표시하려면 ![InfoOutline](/help/assets/icons/InfoOutline.svg)을 선택합니다.


1. 하나 이상의 데이터 세트를 선택하고 **[!UICONTROL 다음]**&#x200B;을 선택합니다. 하나 이상의 이벤트 또는 요약 데이터 세트가 연결의 일부가 되어야 합니다.

1. **[!UICONTROL 데이터 세트 추가]** 대화 상자의 ➋ **[!UICONTROL 데이터 세트 설정]** 단계에서 [선택한 데이터 세트 각각의 설정](#dataset-settings)을 하나씩 구성합니다.

   ![Add datasets](assets/add-dataset-b2b.png)

1. 구성된 데이터 세트를 연결에 추가하려면 **[!UICONTROL 데이터 세트 추가]**&#x200B;를 선택합니다. 추가하려는 각 데이터 세트에 대한 모든 필수 설정을 제공하지 않은 경우, 알림을 받습니다.

   또는 **[!UICONTROL 취소]**&#x200B;를 선택하여 연결에 대한 데이터 세트 추가를 취소할 수 있습니다. 또는 **[!UICONTROL 뒤로]**&#x200B;를 선택하여 ➊ **[!UICONTROL 데이터 세트 선택]** 단계로 돌아갑니다.


### 데이터 세트 편집

연결에 대해 이미 구성된 데이터 세트를 편집하려면 **[!UICONTROL 연결]** > **[!UICONTROL _연결 이름_]** 인터페이스에서 다음을 수행합니다.


#### 사용자 기반 연결용

1. ![편집](/help/assets/icons/Edit.svg) **[!UICONTROL 연결 편집]**&#x200B;을 선택합니다.
1. 편집할 데이터 세트 테이블에 나열된 데이터 세트에 대해 ![자세히](/help/assets/icons/More.svg)를 선택합니다.
1. ![편집](/help/assets/icons/Edit.svg) **[!UICONTROL 데이터 세트 편집]**&#x200B;을 선택합니다.

1. ❶ **[!UICONTROL 데이터 집합 설정]**&#x200B;에서 **[!UICONTROL 데이터 집합 편집: _데이터 집합 이름_]**&#x200B;대화 상자에서 [데이터 집합 설정](#dataset-settings)을 구성하십시오.

   ![Edit dataset](assets/edit-dataset-b2c.png)

   변경하는 경우 계속하기 전에 데이터 세트에 필요한 모든 설정을 지정해야 합니다. 필수 입력이 누락된 경우 계속할 수 없습니다. ![AlertRed](/help/assets/icons/AlertRed.svg) 및 빨간색 설명은 입력 또는 선택한 값이 없는 필수 필드를 식별합니다.

   >[!NOTE]
   >
   >저장된 연결의 일부인 [애드 혹](#ad-hoc-dataset) 또는 [관계형](#relational-dataset) 데이터 세트에 대한 **[!UICONTROL 데이터 세트 유형]**, **[!UICONTROL 개인 ID]**, **[!UICONTROL ID 네임스페이스]** 및 **[!UICONTROL 타임스탬프]**&#x200B;를 편집할 수 없습니다. 이러한 설정을 변경하려면 다음과 같은 작업을 수행합니다.
   >
   >1. 연결에서 기존의 애드 혹 또는 관계형 데이터 세트를 삭제합니다.
   >1. 업데이트된 설정이 있는 동일한 데이터 세트를 연결에 추가합니다.
   >

   연결에서 데이터 집합을 제거하려면 ![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**&#x200B;을(를) 선택하십시오.

   데이터 집합에 필요한 설정을 모두 구성했으면 **[!UICONTROL 다음]**&#x200B;을 선택합니다.

1. ❷ **[!UICONTROL 데이터 세트 미리 보기]**&#x200B;에서는 최근에 수집된 데이터의 간단한 데이터 집합을 기반으로 하는 각 데이터 세트에 대한 미리 보기를 볼 수 있습니다.

   ![연결의 일부로 데이터 세트를 추가하는 동안 데이터 세트 미리 보기](/help/connections/assets/add-dataset-preview.png)

   * 테이블의 각 열에 대한 네임스페이스를 표시하려면 **[!UICONTROL 열 네임스페이스 표시]**&#x200B;를 사용하도록 설정하십시오.
   * 샘플 데이터를 검색하려면 ![검색](/help/assets/icons/Search.svg)을 사용하십시오.
   * 표시할 열을 구성하려면 ![ColumnSetting](/help/assets/icons/ColumnSetting.svg)을 선택합니다. <br/>테이블 사용자 지정&#x200B;**대화 상자에서:**
     1. 테이블에 표시할 열을 선택합니다.
     1. **[!UICONTROL 적용]**&#x200B;을 선택하여 선택 항목을 적용하거나 **[!UICONTROL 취소]**&#x200B;을 선택하여 선택 항목을 취소합니다.
   * 배열 또는 개체 데이터가 포함된 열의 데이터를 표시하려면 **[!UICONTROL 값]**&#x200B;을(를) 선택하십시오.

   **[!UICONTROL 데이터 집합 정보]** 창에는 데이터 집합에 대한 세부 정보가 표시됩니다. **[!UICONTROL 스키마]** 또는 **[!UICONTROL 데이터 집합]** 값을 선택하여 새 탭에서 Experience Platform의 인터페이스를 엽니다.

   * 연결에서 데이터 집합을 제거하려면 ![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**&#x200B;을(를) 선택하십시오.
   * 뒤로 돌아가려면 **[!UICONTROL 뒤로]**&#x200B;를 선택하세요.
   * 연결에 데이터 세트 추가를 취소하려면 **[!UICONTROL 취소]**&#x200B;를 선택하십시오.

1. 데이터 세트 설정을 적용하려면 **[!UICONTROL 적용]**&#x200B;을 선택합니다. 취소하려면 **[!UICONTROL 취소]**&#x200B;를 선택합니다.


#### 계정 기반 연결용

1. ![편집](/help/assets/icons/Edit.svg) **[!UICONTROL 연결 편집]**&#x200B;을 선택합니다.
1. 편집할 데이터 세트 테이블에 나열된 데이터 세트에 대해 ![자세히](/help/assets/icons/More.svg)를 선택합니다.
1. ![편집](/help/assets/icons/Edit.svg) **[!UICONTROL 데이터 세트 편집]**&#x200B;을 선택합니다.

1. **[!UICONTROL 데이터 세트 편집: _데이터 세트 이름_]**&#x200B;대화 상자에서 [데이터 세트 설정](#dataset-settings)을 구성합니다.

   ![Edit dataset](assets/edit-dataset-b2b.png)

   >[!NOTE]
   >
   >저장된 연결의 일부인 [애드 혹](#ad-hoc-dataset) 또는 [관계형](#relational-dataset) 데이터 세트에 대한 **[!UICONTROL 데이터 세트 유형]**, **[!UICONTROL 개인 ID]**, **[!UICONTROL ID 네임스페이스]** 및 **[!UICONTROL 타임스탬프]**&#x200B;를 편집할 수 없습니다. 이러한 설정을 변경하려면 다음과 같은 작업을 수행합니다.
   >
   >1. 연결에서 기존의 애드 혹 또는 관계형 데이터 세트를 삭제합니다.
   >1. 업데이트된 설정이 있는 동일한 데이터 세트를 연결에 추가합니다.
   >

1. 데이터 세트 설정을 적용하려면 **[!UICONTROL 적용]**&#x200B;을 선택합니다. 취소하려면 **[!UICONTROL 취소]**&#x200B;를 선택합니다.

### 데이터 세트 설정

데이터 세트를 추가하거나 기존 데이터 세트를 편집할 때 각 데이터 세트에 대한 데이터 세트 설정을 구성합니다. 사용 가능한 설정은 [데이터 세트 유형](#dataset-types) 및 연결 유형(개인 기반 또는 [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} 계정 기반)에 따라 다릅니다.

모든 데이터 세트 및 데이터 세트 유형에는 새 데이터를 가져오고 다시 채우기를 요청할지 여부와 같은 [일반 설정 및 세부 정보](#general-dataset-settings-and-details)가 있습니다.



#### 이벤트 데이터 세트 {#event-dataset-settings}


이벤트 데이터 세트에 대한 특정 설정은 연결 유형에 따라 다릅니다.

##### 개인 기반 연결

![이벤트 데이터 세트 설정 B2C](assets/event-dataset-settings-b2c.png)

개인 기반 연결의 이벤트 데이터 세트에 대해 다음을 지정할 수 있습니다.

| 설정 | 설명 |
| --- | --- |
| **[!UICONTROL 개인 ID]** | 사용 가능한 ID의 드롭다운 메뉴에서 개인 ID를 선택합니다. 해당 ID는 Experience Platform의 데이터 세트 스키마에 정의되어 있습니다. ID 맵을 개인 ID로 사용하는 방법에 대한 자세한 내용은 [ID 맵을 개인 ID로 사용](#use-identity-map-as-a-person-id)을 참조하십시오.<p>선택할 개인 ID가 없는 경우, 스키마에 정의된 개인 ID가 없음을 의미합니다. 자세한 내용은 [UI에서 ID 필드 정의](https://experienceleague.adobe.com/ko/docs/experience-platform/xdm/ui/fields/identity)를 참조하십시오. <p>선택한 개인 ID의 값은 대소문자를 구분하는 것으로 간주됩니다. 예를 들어 `abc123` 및 `ABC123`은 서로 다른 두 값입니다.<p>레코드에 이벤트 데이터 세트의 개인 ID로 선택한 ID에 대한 값이 없는 경우 레코드를 건너뜁니다. |
| **[!UICONTROL ID 결합 활성화]** | 이 이벤트 데이터 세트에 대해 [ID 결합을 활성화](/help/stitching/overview.md)하려면 선택합니다. |
| **[!UICONTROL 타임스탬프]** | 이 설정은 Experience Platform의 이벤트 기반 스키마에서 기본 타임스탬프 필드로 자동 설정됩니다. |
| **[!UICONTROL 행 필터링 사용]** | [행 필터링을 사용하도록 설정](#enable-row-filtering)을 선택합니다. |
| **[!UICONTROL 데이터 소스 유형]** | 데이터 소스 유형을 선택합니다. 데이터 소스 유형에는 다음이 포함됩니다. <ul><li>[!UICONTROL 웹 데이터]</li><li>[!UICONTROL 모바일 앱 데이터]</li><li>[!UICONTROL POS 데이터]</li><li>[!UICONTROL CRM 데이터]</li><li>[!UICONTROL 설문 조사 데이터]</li><li>[!UICONTROL 콜 센터 데이터]</li><li>[!UICONTROL 제품 데이터]</li><li> [!UICONTROL 계정 데이터]</li><li> [!UICONTROL 트랜잭션 데이터]</li><li>[!UICONTROL 고객 피드백 데이터]</li><li> [!UICONTROL 기타]</li></ul>이 필드는 사용 중인 데이터 소스 유형을 파악하는 데 사용됩니다. |
| **[!UICONTROL 데이터 소스 설명]** | 데이터 소스 유형으로 기타를 선택했을 때 데이터 소스에 대한 설명입니다. |


##### 계정 기반 연결

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

계정 기반 연결의 이벤트 데이터 세트에 대해 다음을 지정할 수 있습니다.

![이벤트 데이터 세트 설정 B2C](assets/event-dataset-settings-b2b.png)

| 설정 | 설명 |
| --- | --- |
| **[!UICONTROL 글로벌 계정 ID]** | 글로벌 계정을 연결에 컨테이너로 추가한 경우에 적용됩니다.<br/>Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 비ID 또는 비개인 ID 필드에서 글로벌 계정 ID(계정의 고유 식별자)를 선택합니다. 포함된 값은 개인-계정 데이터 세트에서 관련 계정 ID 정보를 사용할 수 없을 때마다 행 수준에서 고유한 계정 ID로 사용됩니다.  <p>레코드에 이벤트 데이터 세트의 계정 ID로 선택한 ID에 대한 값이 없는 경우 레코드를 건너뜁니다. |
| **[!UICONTROL 계정 ID]** | Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 ID에서 계정 ID(계정에 대한 고유 식별자)를 선택합니다. 글로벌 계정을 연결에 컨테이너로 추가하지 않은 경우에 적용됩니다. |
| **[!UICONTROL 기회 ID]** | Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 ID에서 기회 ID(기회에 대한 고유 식별자)를 선택합니다. |
| **[!UICONTROL 구매 그룹 ID]** | Experience Platform의 데이터 세트 스키마에 정의된 사용 가능한 ID 중에서 구매 그룹 ID(구매 그룹에 대한 고유 식별자)를 선택합니다. |
| **[!UICONTROL 개인 ID]** | 사용 가능한 ID의 드롭다운 메뉴에서 개인 ID를 선택합니다. 이러한 ID는 Experience Platform의 데이터 세트 스키마에 정의되어 있습니다. ID 맵을 개인 ID로 사용하는 방법에 대한 자세한 내용은 [ID 맵을 개인 ID로 사용](#id-map)을 참조하십시오.<p>선택할 개인 ID가 없는 경우 하나 이상의 개인 ID가 스키마에 정의되어 있지 않음을 의미합니다. 자세한 내용은 [UI에서 ID 필드 정의](https://experienceleague.adobe.com/ko/docs/experience-platform/xdm/ui/fields/identity)를 참조하십시오. <p>선택한 개인 ID의 값은 대소문자를 구분하는 것으로 간주됩니다. 예를 들어 `abc123` 및 `ABC123`은 서로 다른 두 값입니다. |
| **[!UICONTROL 타임스탬프]** | 이 설정은 Experience Platform의 이벤트 기반 스키마에서 기본 타임스탬프 필드로 자동 설정됩니다. |
| **[!UICONTROL 데이터 소스 유형]** | 데이터 소스 유형을 선택합니다. 데이터 소스 유형에는 다음이 포함됩니다. <ul><li>[!UICONTROL 웹 데이터]</li><li>[!UICONTROL 모바일 앱 데이터]</li><li>[!UICONTROL POS 데이터]</li><li>[!UICONTROL CRM 데이터]</li><li>[!UICONTROL 설문 조사 데이터]</li><li>[!UICONTROL 콜 센터 데이터]</li><li>[!UICONTROL 제품 데이터]</li><li> [!UICONTROL 계정 데이터]</li><li> [!UICONTROL 트랜잭션 데이터]</li><li>[!UICONTROL 고객 피드백 데이터]</li><li> [!UICONTROL 기타]</li></ul>이 필드는 사용 중인 데이터 소스 유형을 파악하는 데 사용됩니다. |
| **[!UICONTROL 데이터 소스 설명]** | 데이터 소스 유형으로 기타를 선택했을 때 데이터 소스에 대한 설명입니다. |
| **[!UICONTROL 행 필터링 사용]** | [행 필터링을 사용하도록 설정](#enable-row-filtering)을 선택합니다. |


##### 행 필터링 활성화

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter"
>title="행 필터링 활성화"
>abstract="행 필터는 어떤 이벤트가 Customer Journey Analytics로 수집되는지를 결정합니다. 일치하는 이벤트만 수집됩니다. 다른 모든 이벤트는 영구적으로 제외되며 보고, 세그먼테이션 또는 분석에 사용할 수 없습니다.<ul><li>최대 10개의 필터를 만들 수 있습니다.</li><li> 조건 변경은 새 데이터에만 적용되며 이전에 수집된 데이터에 소급하여 영향을 미치거나 내역 채우기를 트리거하지 않습니다.</li></ul>"

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_field"
>title="필드"
>abstract="조건에 사용할 데이터 세트에서 필드를 선택합니다. 모든 유형의 필드를 사용할 수 있습니다."

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_operator"
>title="조건"
>abstract="연산자를 선택합니다. 이 연산자는 선택한 필드를 값과 비교하여 해당 필드의 유효성을 검사하는 데 사용됩니다."

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_values"
>title="값"
>abstract="값을 하나 이상 입력합니다. 정확한 문자열 값이 사용됩니다. 값을 구분하려면 쉼표를 사용하십시오. 쉼표로 구분된 각 값은 고유 값으로 간주되며 조건에 포함됩니다."

행 필터링은 이벤트 데이터 세트에서 수집되는 데이터의 양을 제한하여 보고 및 분석을 위해 Customer Journey Analytics 이벤트 컨테이너에서 사용할 수 있는 데이터를 제한합니다. 이벤트 데이터 세트의 특정 데이터를 Customer Journey Analytics에서 사용할 수 없게 하려면 행 필터링을 고려하십시오.

{{release-limited-testing-section}}

Customer Journey Analytics에 수집되는 이벤트를 확인하려면 행 필터링을 활성화합니다. 조건과 일치하는 이벤트만 수집됩니다. 다른 모든 이벤트는 영구적으로 제외되며 Customer Journey Analytics에서 보고, 세그먼테이션 또는 분석에 사용할 수 없습니다.

* 최대 10개의 조건을 만들 수 있습니다.
* 행 필터링의 조건에 대한 변경 사항은 변경 후 수집된 새 데이터에만 적용되며 이전 데이터에는 영향을 주지 않거나 내역 채우기를 트리거하지 않습니다.

>[!CAUTION]
>
>행 필터링을 신중하게 사용하십시오. 수집 중에 제외된 행은 필터를 제거하여 복구할 수 없습니다. 제외된 내역 데이터를 복구하려면 전체 채우기가 필요합니다.
>

행 필터링을 사용하려면 **[!UICONTROL 행 필터링 사용]**&#x200B;을 선택하세요. 그런 다음 조건을 추가, 수정, 결합 및 삭제할 수 있습니다.

![행 필터링 사용](./assets/enable-row-filtering.png)

* 조건을 추가하려면:

  1. ![AddCircle](/help/assets/icons/AddCircle.svg) **[!UICONTROL 조건 추가]**&#x200B;를 선택합니다.
  1. 조건에 대한 세부 정보를 제공합니다.
     1. 이벤트 데이터에서 필드를 선택하려면 **[!UICONTROL 필드]** 드롭다운 메뉴를 사용하십시오. 이벤트 데이터 세트와 연결된 스키마에 정의된 모든 필드를 선택할 수 있습니다.
     1. 연산자를 선택하려면 **[!UICONTROL 연산자]** 드롭다운 메뉴를 사용하십시오. 다음 중 하나를 선택할 수 있습니다.
        * **[!UICONTROL 같음]**. 선택한 필드가 지정된 값과 같은 행을 포함합니다.
        * **[!UICONTROL 다음 중 1개 이상의 항목과 같음]**. 선택한 필드가 지정된 값 중 하나와 같은 행을 포함합니다.
        * **[!UICONTROL 같지 않음]**. 선택한 필드가 지정된 값과 같지 않은 행을 포함합니다.
        * **[!UICONTROL 다음 중 같은 항목 없음]**. 선택한 필드가 지정된 값과 같지 않은 행을 포함합니다.
     1. 값을 하나 이상 입력합니다. 정확한 문자열 값이 사용됩니다. 쉼표(`,`)를 사용하여 값을 구분하십시오. 쉼표로 구분된 각 값은 고유 값으로 간주되며 조건에 포함됩니다. 녹색 ![확인 표시](/help/assets/icons/Checkmark.svg)는 올바른 입력을 나타냅니다.

* 조건을 삭제하려면 다음을 수행합니다.

  * 조건 내에서 ![CrossSize300](/help/assets/icons/CrossSize300.svg)을(를) 선택하십시오.

* 조건을 결합하려면 다음을 수행합니다.

  * 각 추가 조건은 연산자 **[!UICONTROL AND]** 또는 **[!UICONTROL OR]**&#x200B;을(를) 사용하여 이전 조건에 연결됩니다. 값 간을 전환할 연산자를 선택합니다.

연결을 저장하면 모든 이벤트 데이터 세트에 대해 활성화된 행 필터링이 해당 시점부터 수집되는 새 행에 적용됩니다. Customer Journey Analytics에 이미 수집된 현재 행은 업데이트되지 않습니다.

기존 수집된 내역 데이터는 자동으로 재처리되지 않습니다. 행 필터링 조건을 이전 데이터에 적용해야 하는 경우 데이터 세트 채우기가 필요합니다. 현재 과거 채우기에는 엔지니어링의 지원이 필요하며 고객은 과거 채우기를 직접 시작할 수 없습니다.

#### 프로필 데이터 세트

프로필 데이터 세트에 대한 특정 설정은 연결 유형에 따라 다릅니다.


##### 개인 기반 연결

![프로필 데이터 세트 설정 B2C](assets/profile-dataset-settings-b2c.png)

개인 기반 연결의 프로필 데이터 세트에 대해 다음을 지정합니다.

| 설정 | 설명 |
| --- | --- |
| **[!UICONTROL 개인 ID]** | 사용 가능한 ID의 드롭다운 메뉴에서 개인 ID를 선택합니다. 해당 ID는 Experience Platform의 데이터 세트 스키마에 정의되어 있습니다. ID 맵을 개인 ID로 사용하는 방법에 대한 자세한 내용은 [ID 맵을 개인 ID로 사용](#id-map)을 참조하십시오.<p>선택할 개인 ID가 없는 경우, 스키마에 정의된 개인 ID가 없는 것입니다. 자세한 내용은 [UI에서 ID 필드 정의](https://experienceleague.adobe.com/ko/docs/experience-platform/xdm/ui/fields/identity)를 참조하십시오. <p>선택한 개인 ID의 값은 대소문자를 구분하는 것으로 간주됩니다. 예를 들어 `abc123` 및 `ABC123`은 서로 다른 두 값입니다. <p>레코드에 프로필 데이터 세트의 개인 ID로 선택한 ID에 대한 값이 없는 경우 레코드를 건너뜁니다. |
| **[!UICONTROL 데이터 소스 유형]** | 데이터 소스 유형을 선택합니다. 데이터 소스 유형에는 다음이 포함됩니다. <ul><li>[!UICONTROL 웹 데이터]</li><li>[!UICONTROL 모바일 앱 데이터]</li><li>[!UICONTROL POS 데이터]</li><li>[!UICONTROL CRM 데이터]</li><li>[!UICONTROL 설문 조사 데이터]</li><li>[!UICONTROL 콜 센터 데이터]</li><li>[!UICONTROL 제품 데이터]</li><li> [!UICONTROL 계정 데이터]</li><li> [!UICONTROL 트랜잭션 데이터]</li><li>[!UICONTROL 고객 피드백 데이터]</li><li> [!UICONTROL 기타]</li></ul>이 필드는 사용 중인 데이터 소스 유형을 파악하는 데 사용됩니다. |
| **[!UICONTROL 데이터 소스 설명]** | 데이터 소스 유형으로 기타를 선택했을 때 데이터 소스에 대한 설명입니다. |

#### 계정 기반 연결

![프로필 데이터 세트 설정 B2B](assets/profile-dataset-settings-b2b.png)

계정 기반 연결의 프로필 데이터 세트에 대해 다음을 지정합니다.

| 설정 | 설명 |
| --- | --- |
| **[!UICONTROL 개인 ID]** | 사용 가능한 ID의 드롭다운 메뉴에서 개인 ID를 선택합니다. 해당 ID는 Experience Platform의 데이터 세트 스키마에 정의되어 있습니다. ID 맵을 개인 ID로 사용하는 방법에 대한 자세한 내용은 [ID 맵을 개인 ID로 사용](#id-map)을 참조하십시오.<p>선택할 개인 ID가 없는 경우, 스키마에 정의된 개인 ID가 없는 것입니다. 자세한 내용은 [UI에서 ID 필드 정의](https://experienceleague.adobe.com/ko/docs/experience-platform/xdm/ui/fields/identity)를 참조하십시오. <p>선택한 개인 ID의 값은 대소문자를 구분하는 것으로 간주됩니다. 예를 들어 `abc123` 및 `ABC123`은 서로 다른 두 값입니다. <p>레코드에 프로필 데이터 세트의 개인 ID로 선택한 ID에 대한 값이 없는 경우 레코드를 건너뜁니다. |
| **[!UICONTROL 글로벌 계정 필드]** | 사용 가능한 ID의 드롭다운 메뉴에서 데이터 세트에 대한 계정 기반 보고를 지원할 글로벌 계정 필드를 선택합니다. 글로벌 계정을 연결에 컨테이너로 추가한 경우 적용할 수 있습니다. |
| **[!UICONTROL 계정 필드]** | 사용 가능한 ID의 드롭다운 메뉴에서 데이터 세트에 대한 계정 기반 보고를 지원할 계정 필드를 선택합니다. 글로벌 계정을 연결에 컨테이너로 추가하지 않은 경우 적용할 수 있습니다. |
| **[!UICONTROL 데이터 소스 유형]** | 데이터 소스 유형을 선택합니다. 데이터 소스 유형에는 다음이 포함됩니다. <ul><li>[!UICONTROL 웹 데이터]</li><li>[!UICONTROL 모바일 앱 데이터]</li><li>[!UICONTROL POS 데이터]</li><li>[!UICONTROL CRM 데이터]</li><li>[!UICONTROL 설문 조사 데이터]</li><li>[!UICONTROL 콜 센터 데이터]</li><li>[!UICONTROL 제품 데이터]</li><li> [!UICONTROL 계정 데이터]</li><li> [!UICONTROL 트랜잭션 데이터]</li><li>[!UICONTROL 고객 피드백 데이터]</li><li> [!UICONTROL 기타]</li></ul>이 필드는 사용 중인 데이터 소스 유형을 파악하는 데 사용됩니다. |
| **[!UICONTROL 데이터 소스 설명]** | 데이터 소스 유형으로 기타를 선택했을 때 데이터 소스에 대한 설명입니다. |

#### 조회 데이터 세트

조회 데이터 세트에 대한 특정 설정은 연결 유형에 따라 다릅니다.

##### 개인 기반 연결

![개인 기반의 조회 이벤트 데이터 세트 설정](assets/lookup-dataset-settings-b2c.png)

개인 기반 연결의 조회 데이터 세트에 대해 다음을 지정합니다.

| 설정 | 설명 |
|---|---|
| **[!UICONTROL 키]** | 조회 데이터 세트에 사용할 키입니다. <p>레코드에 조회 데이터 세트에 대해 선택한 키의 값이 없는 경우, 레코드를 건너뜁니다. |
| **[!UICONTROL 일치하는 키]** | 이벤트 데이터 세트 중 하나에 연결할 일치하는 키입니다. 이 목록이 비어 있다면 이벤트 데이터 세트를 추가하거나 구성하지 않았을 가능성이 높습니다. |
| **[!UICONTROL 데이터 소스 유형]** | 데이터 소스 유형을 선택합니다. 데이터 소스 유형에는 다음이 포함됩니다. <ul><li>[!UICONTROL 웹 데이터]</li><li>[!UICONTROL 모바일 앱 데이터]</li><li>[!UICONTROL POS 데이터]</li><li>[!UICONTROL CRM 데이터]</li><li>[!UICONTROL 설문 조사 데이터]</li><li>[!UICONTROL 콜 센터 데이터]</li><li>[!UICONTROL 제품 데이터]</li><li> [!UICONTROL 계정 데이터]</li><li> [!UICONTROL 트랜잭션 데이터]</li><li>[!UICONTROL 고객 피드백 데이터]</li><li> [!UICONTROL 기타]</li></ul>이 필드는 사용 중인 데이터 소스 유형을 파악하는 데 사용됩니다. |
| **[!UICONTROL 데이터 소스 설명]** | 데이터 소스 유형으로 기타를 선택했을 때 데이터 소스에 대한 설명입니다. |
| **[!UICONTROL 데이터 세트 변환]** | 특정 B2B 조회 데이터 세트의 경우 적절한 B2B 개인 기반 보고 시나리오에 맞게 데이터 세트 변환을 활성화할 수 있습니다. 자세한 내용은 [B2B 조회를 위해 데이터 세트 변환](transform-datasets-b2b-lookups.md)을 참조하십시오. |



##### 계정 기반 연결

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

![계정 기반의 조회 이벤트 데이터 세트 설정](assets/lookup-dataset-settings-b2b.png)

계정 기반 연결의 조회 데이터 세트에 대해 다음을 지정할 수 있습니다.

| 설정 | 설명 |
|---|---|
| **[!UICONTROL 키]** | 조회 데이터 세트에 사용할 키입니다. <p>레코드에 조회 데이터 세트에 대해 선택한 키의 값이 없는 경우, 레코드를 건너뜁니다. |
| **[!UICONTROL 일치하는 키 유형]** | 데이터 세트를 연결하는 방법을 선택합니다. **[!UICONTROL 필드로 일치]** 또는 **[!UICONTROL 컨테이너로 일치]** 중에서 선택할 수 있습니다. 자세한 내용은 [컨테이너 또는 필드로 일치](/help/getting-started/cja-b2b-concepts-features.md#match-by-container-or-field)를 참조하십시오. |
| **[!UICONTROL 일치하는 키]** | 이벤트 데이터 세트 중 하나에 연결할 일치하는 키입니다. 이 목록이 비어 있다면 이벤트 데이터 세트를 추가하거나 구성하지 않았을 가능성이 높습니다. <br/><br/>선택한 **[!UICONTROL 일치하는 키 유형]**&#x200B;에 따라 적절한 값을 선택합니다.<ul><li>**[!UICONTROL 필드로 일치]**: ![필드로 일치](assets/match-by-field.png)<br/>이벤트 데이터 세트 중 하나에 연결하려면 **[!UICONTROL 일치하는 키]** 드롭다운 메뉴에서 필드를 선택합니다. 이 목록이 비어 있다면 이벤트 데이터 세트를 추가하거나 구성하지 않았을 가능성이 높습니다.</li><li>**[!UICONTROL 컨테이너로 일치]**: ![컨테이너로 일치](assets/match-by-container.png)<br/>이벤트 데이터 세트 중 하나에 연결하는 데 사용할 **[!UICONTROL 일치하는 키]** 드롭다운 메뉴에서 컨테이너를 선택합니다. 연결 설정의 일부로 포함한 컨테이너에 따라 선택 가능한 컨테이너가 결정됩니다.</li></ul> |
| **[!UICONTROL 글로벌 계정 필드]** | 계정 기반 보고에 사용할 글로벌 계정 ID입니다. |



#### 요약 데이터 세트

요약 데이터 세트에 대한 특정 설정은 다음과 같습니다.

| 설정 | 설명 |
|---|---|
| **[!UICONTROL 타임스탬프]** | 이 설정은 Experience Platform의 이벤트 기반 스키마에서 기본 타임스탬프 필드로 자동 설정됩니다. |
| **[!UICONTROL 시간대]** | 시계열 요약 데이터에 적합한 시간대를 선택합니다. |
| **[!UICONTROL 세부 기간]** | 현재 시간 또는 일별로 요약 데이터를 집계하는 데 사용되는 시간 프레임을 나타냅니다. 데이터 세트의 데이터에서 파생됩니다. |


#### 애드 혹 데이터 세트

>[!NOTE]
>
>구성 및 선택할 수는 있지만, 성능상의 이유로 시계열(이벤트, 요약) 데이터에 임시 데이터 세트를 사용하지 마십시오. 관계형 또는 일반 XDM 기반 데이터 세트는 애드 혹 데이터 세트보다 시계열 데이터에 훨씬 적합합니다.

애드 혹 데이터 세트에 대한 특정 설정은 다음과 같습니다.

| 설정 | 선택한 데이터 세트 유형 | 설명 |
|---|---|---|
| **[!UICONTROL 데이터 세트 유형]** | 해당 사항 없음 | 애드 혹 데이터 세트의 데이터 유형입니다. 가능한 값은 **[!UICONTROL Event]**, **[!UICONTROL Profile]**([!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}에는 사용할 수 없음), **[!UICONTROL Lookup]** 및 **[!UICONTROL Summary]**&#x200B;입니다. 계정 기반 연결에 애드혹 프로필 데이터를 사용하려면 **[!UICONTROL 조회]**&#x200B;를 **[!UICONTROL 데이터 세트 유형]**(으)로 선택하고 **[!UICONTROL 키]** 및 **[!UICONTROL 일치하는 키]**&#x200B;를 사용하여 계정 데이터를 가져옵니다. |
| **[!UICONTROL 개인 ID]** | 이벤트, 프로필 | 개인 ID를 나타내는 애드 혹 또는 관계형 스키마의 필드를 선택합니다. 이 필드는 데이터 세트의 어떠한 필드도 될 수 있습니다. **[!UICONTROL ID 네임스페이스 필드]** 또는 **[!UICONTROL 비 ID 필드]**&#x200B;에서 선택합니다. <br/>애드 혹 스키마의 필드 중 하나 이상에 ID 레이블이 지정되고 ID 네임스페이스가 있는 경우에만 **[!UICONTROL ID 네임스페이스]**&#x200B;에서 식별자를 선택할 수 있습니다. |
| **[!UICONTROL ID 네임스페이스]** | 이벤트 | **[!UICONTROL 비 ID]** 필드에서 개인 ID를 선택한 경우, ID 네임스페이스를 선택합니다. |
| **[!UICONTROL 타임스탬프]** | 이벤트, 요약 | 타임스탬프 필드를 나타내는 애드 혹 스키마에서 필드를 선택합니다. 이 필드는 사용 가능한 `DateTime` 형식의 필드일 수 있습니다. |
| **[!UICONTROL 키]** | 조회 | 조회 데이터 세트에 사용할 키입니다.<br/>레코드에 조회 데이터 세트에 대해 선택한 키의 값이 없는 경우, 레코드를 건너뜁니다. |
| **[!UICONTROL 일치하는 키]** | 조회 | 이벤트 또는 조회 데이터 세트 중 하나에 연결할 일치하는 키입니다. 이 목록이 비어 있다면 이벤트 또는 조회 데이터 세트를 추가하거나 구성하지 않았을 가능성이 높습니다. |


#### 관계형 데이터 세트

>[!NOTE]
>
>관계형 데이터 세트는 예정된 Customer Journey Analytics용 Adobe Experience Platform Data Mirror 기능을 지원하는 데 주로 사용됩니다.
>

{{relational-dataset-important}}

관계형 데이터 세트에 대한 특정 설정은 다음과 같습니다.

| 설정 | 선택한 데이터 세트 유형 | 설명 |
|---|---|---|
| **[!UICONTROL 데이터 세트 유형]** | 해당 사항 없음 | 관계형 데이터 세트의 데이터 유형입니다.<br/>데이터 세트에 시계열 데이터가 포함되어 있는 경우, 가능한 값은 **[!UICONTROL 이벤트]** 및 **[!UICONTROL 요약]**&#x200B;입니다. <br/>데이터 집합에 레코드 데이터가 들어 있는 경우 가능한 값은 **[!UICONTROL Profile]**([!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/ko/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}에는 사용할 수 없음) 및 **[!UICONTROL Lookup]**&#x200B;입니다. 계정 기반 연결에 관계형 프로필 데이터를 사용하려면 **[!UICONTROL 조회]**&#x200B;를 **[!UICONTROL 데이터 세트 유형]**(으)로 선택하고 **[!UICONTROL 키]** 및 **[!UICONTROL 일치하는 키]**&#x200B;를 사용하여 계정 데이터를 가져옵니다. |
| **[!UICONTROL 개인 ID]** | 이벤트, 프로필 | 개인 ID를 나타내는 관계형 스키마에서 필드를 선택합니다. 선택 항목은 ID로 표시되고 ID 네임스페이스가 있는 관계형 스키마의 필드 목록으로 제한됩니다. |
| **[!UICONTROL 타임스탬프]** | 이벤트, 요약 | 스키마에서 타임스탬프 설명자로 정의된 필드입니다. 이 필드는 자동으로 채워집니다. |
| **[!UICONTROL 키]** | 조회 | 조회 데이터 세트에 사용할 키입니다.<br/>레코드에 조회 데이터 세트에 대해 선택한 키의 값이 없는 경우, 레코드를 건너뜁니다. |
| **[!UICONTROL 일치하는 키]** | 조회 | 이벤트 데이터 세트 중 하나에 연결할 일치하는 키입니다. 이 목록이 비어 있다면 이벤트 또는 조회 데이터 세트를 추가하거나 구성하지 않았을 가능성이 높습니다. |


#### 일반 데이터 세트 설정 및 세부 정보

각(유형) 데이터 세트에는 다음과 같은 공통 설정이 있습니다.

{{common-dataset-settings}}


### 데이터 재수집

경우에 따라 하나 이상의 데이터 세트의 데이터를 연결로 재수집해야 합니다. 애드 혹 또는 관계형 데이터 세트의 경우, [삭제 후 데이터 세트를 다시 추가](#edit-a-dataset)해야 합니다. 다른 데이터 세트의 경우, 설정을 업데이트할 수 있습니다. 이렇게 하려면 다음 작업을 수행하십시오.

1. 데이터를 재수집할 데이터 세트:

   1. 다음 중 하나를 변경합니다.

      * 이미 수집된 이벤트 데이터 세트의 식별자(개인 ID, 계정 ID 또는 기타 ID)입니다.
      * 이미 수집된 프로필 또는 조회 데이터 세트의 키, 일치하는 키 또는 일치하는 키 유형(필드 또는 컨테이너)입니다.

      또는 데이터 세트에서 **[!UICONTROL 기존 데이터 채우기 모두 채우기]**&#x200B;를 전환할 수 있습니다.

   1. 데이터 세트에 대한 변경 내용을 **[!UICONTROL 적용]**&#x200B;합니다.



1. 연결을 **[!UICONTROL 저장]**&#x200B;합니다. 특정 데이터 세트에 대한 데이터가 재수집됩니다.


### 데이터 세트 삭제

데이터 세트를 삭제하면 삭제의 영향에 대한 알림이 표시됩니다. 데이터 세트를 삭제하면 관련된 모든 연결, 데이터 보기 및 프로젝트에 영향을 미칠 수 있습니다. 또한 연결에서 유일한 이벤트 또는 요약 데이터 세트를 삭제하면 다른 이벤트 또는 요약 데이터 세트를 추가하라는 메시지가 표시됩니다. 하나 이상의 이벤트 또는 요약 데이터 세트가 포함된 연결만 저장할 수 있습니다.


### 이전 채우기

인터페이스에서 ![기록](/help/assets/icons/History.svg) **[!UICONTROL 이전 채우기]**&#x200B;를 선택하면 **[!UICONTROL 이전 채우기: _데이터 세트 이름_]**&#x200B;대화 상자에 데이터 세트에서 가장 최근 채우기가 표시됩니다.


## 연결 미리보기 {#preview}

생성한 연결을 미리 보려면 연결 설정 대화 상자에서 ![PageSearch](/help/assets/icons/PageSearch.svg) **[!UICONTROL 연결 미리보기]**&#x200B;를 선택합니다.

![연결 미리보기](assets/create-conn4.png)

이 미리보기에는 연결 구성을 나열하는 열이 일부 있습니다. 표시되는 열 유형은 개별 데이터 세트에 따라 다릅니다.


## 연결 맵

연결의 일부로 포함된 데이터 세트 간의 관계 맵을 보려면 연결 설정 대화 상자에서 ![GraphPathing](/help/assets/icons/GraphPathing.svg) **[!UICONTROL 연결 맵]**&#x200B;을 선택합니다.

![연결 맵](assets/connectionmap.png)

이 맵은 연결을 정의한 방법을 이해하는 데 도움이 됩니다. 컨테이너와 식별자를 사용하여 이벤트, 프로필, 조회 및 요약 데이터 세트 간의 관계를 설정하는 방법입니다.


## 숫자 필드를 조회 키 및 조회 값으로 사용 {#numeric}

이 조회 기능은 비용 또는 이윤과 같은 숫자 필드를 문자열 기반 키 필드에 추가할 때 유용합니다. 숫자 값을 키 또는 값으로 조회에 포함할 수 있습니다. 조회 스키마에서는 제품 이름, COGS, 마케팅 비용 또는 이윤에 숫자 값이 연결되어 있을 수 있습니다. 다음은 Adobe Experience Platform의 조회 스키마 예제입니다.

![조회 스키마](assets/schema.png)

이제 이러한 값을 Customer Journey Analytics 보고에 지표 또는 차원으로 가져오도록 지원합니다. 연결을 설정하고 조회 데이터 세트를 가져올 때 데이터 세트를 편집하여 [!UICONTROL 키] 및 [!UICONTROL 일치하는 키]를 선택할 수 있습니다.

![데이터 세트 편집](assets/lookup-dataset.png)

이 연결을 기준으로 데이터 보기를 설정할 때 숫자 값을 데이터 보기에 구성 요소로 추가합니다. 이 데이터 보기를 기반으로 하는 프로젝트는 이러한 숫자 값을 보고할 수 있습니다.

## ID 맵을 개인 ID로 사용 {#id-map}

Customer Journey Analytics에서는 개인 ID로 ID 맵을 사용하는 기능을 지원합니다. ID 맵은 키 값 쌍을 업로드할 수 있는 맵 데이터 구조입니다. 키는 ID 네임스페이스이며, 값은 ID 값을 가지는 구조입니다. ID 맵은 업로드된 각 행/이벤트에 존재하며 각 행에 따라 채워집니다.

ID 맵은 [ExperienceEvent XDM](https://experienceleague.adobe.com/ko/docs/experience-platform/xdm/home) 클래스 기반의 스키마를 사용하는 데이터 세트에 사용 가능합니다. Customer Journey Analytics 연결에 이러한 데이터 세트를 포함하도록 선택하는 경우 필드를 기본 ID나 ID 맵으로 선택하는 옵션이 제공됩니다.

![](assets/idmap1.png)

ID 맵을 선택하면 두 가지 추가 구성 옵션이 제공됩니다.

| 옵션 | 설명 |
|---|---|
| **[!UICONTROL 기본 ID 네임스페이스 사용]** | 이 옵션을 통해 Customer Journey Analytics는 ID 맵에서 `primary=true` 속성으로 표시된 ID를 찾아 해당 행의 개인 ID로 사용합니다. 이 ID는 Experience Platform에서 파티셔닝에 사용하는 기본 키입니다. 이 ID는 Customer Journey Analytics 개인 ID로 사용하기에 가장 적합한 후보이기도 합니다(Customer Journey Analytics 연결에 데이터 세트가 구성되는 방법에 따라 다름). |
| **[!UICONTROL 네임스페이스]** | (이 옵션은 기본 ID 네임스페이스를 사용하지 않는 경우에만 사용할 수 있습니다.) ID 네임스페이스는 [Experience Platform Identity Service](https://experienceleague.adobe.com/ko/docs/experience-platform/identity/features/namespaces)의 구성 요소입니다. 네임스페이스는 ID가 연관되는 컨텍스트의 지표 역할을 합니다. 네임스페이스를 지정하면 Customer Journey Analytics에서 각 행의 ID 맵을 검색하여 이 네임스페이스 키를 찾고 해당 네임스페이스 아래의 ID를 해당 행의 개인 ID로 사용합니다. Customer Journey Analytics에서는 사용 중인 네임스페이스가 무엇인지 확인하기 위해서 모든 행의 전체 데이터 세트를 스캔할 수 없으므로 가능한 모든 네임스페이스가 드롭다운 메뉴에 표시됩니다. 데이터에 어떤 네임스페이스가 지정되어 있는지 알아두어야 합니다. 이러한 네임스페이스는 자동으로 검색되지 않습니다. |

{style="table-layout:auto"}

### ID 맵 엣지 케이스 {#id-map-edge}

이 테이블은 엣지 케이스가 있을 때 두 가지 구성 옵션과 이러한 사례가 처리되는 방식을 보여 줍니다.

| 옵션 | ID가 해당 ID 맵에 없음 | 여러 ID가 기본 ID로 표시되지 않음 | 여러 ID가 기본 ID로 표시됨 | 기본 ID로 표시되었거나 표시되지 않은 단일 ID | ID가 기본으로 표시된 잘못된 네임스페이스 |
|---|---|---|---|---|---|
| **[!UICONTROL 기본 ID 네임스페이스 사용]이 선택됨**<br/>![&#x200B;기본 ID 네임스페이스 사용](assets/use-primary-identity-namespace.png) | Customer Journey Analytics에서 해당 행을 제외합니다. | 기본 ID가 지정되지 않았으므로 Customer Journey Analytics에서 해당 행을 제외합니다. | 모든 네임스페이스에서 기본 ID로 표시된 모든 ID가 목록으로 추출됩니다. 그런 다음 알파벳순으로 정렬됩니다. 이렇게 정렬되면 첫 번째 ID가 있는 첫 번째 네임스페이스가 개인 ID로 사용됩니다. | 단일 ID가 개인 ID로 사용됩니다. | 네임스페이스가 유효하지 않을 수 있지만(Adobe Experience Platform에 없음) Customer Journey Analytics는 해당 네임스페이스 아래의 기본 ID를 개인 ID로 사용합니다. |
| **[!UICONTROL 특정 ID 맵 네임스페이스]이(가) 선택됨**<br/>![&#x200B;기본 ID 네임스페이스를 사용하지 않음](assets/not-use-primary-identity-namespace.png) | Customer Journey Analytics에서 해당 행을 제외합니다. | 선택한 네임스페이스 아래의 모든 ID가 목록으로 추출되며 첫 번째 ID를 개인 ID로 사용합니다. | 선택한 네임스페이스 아래의 모든 ID가 목록으로 추출되며 첫 번째 ID를 개인 ID로 사용합니다. | 선택한 네임스페이스 아래의 모든 ID가 목록으로 추출되며 첫 번째 ID를 개인 ID로 사용합니다. | 선택한 네임스페이스 아래의 모든 ID가 목록으로 추출되며 첫 번째 ID를 개인 ID로 사용합니다. (연결 생성 시 올바른 네임스페이스만 선택할 수 있으므로 잘못된 네임스페이스/ID를 개인 ID로 사용할 수 없습니다.) |

{style="table-layout:auto"}

## 일일 평균 이벤트 수 계산 {#average-number}

이 계산은 연결의 모든 데이터 세트에 대해 수행됩니다.

1. [Adobe Experience Platform 쿼리 서비스](https://experienceleague.adobe.com/ko/docs/experience-platform/query/home)로 이동하여 쿼리를 만듭니다.

   쿼리는 다음과 같습니다.

   ```
   Select AVG(A.total_events) from (Select DISTINCT COUNT (*) as total_events, date(TIMESTAMP) from analytics_demo_data GROUP BY 2 Having total_events>0) A;
   ```

   이 예에서 “analytics_demo_data”는 데이터 세트의 이름입니다.

2. Adobe Experience Platform에 있는 모든 데이터 세트를 표시하려면 `Show Tables` 쿼리를 수행하십시오.


>[!MORELIKETHIS]
>
>* [데이터 수집 개요](/help/data-ingestion/data-ingestion.md)
>* 블로그: [Adobe Customer Journey Analytics에서 이벤트, 조회 및 프로필 데이터 세트를 활용하는 방법](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/how-to-leverage-event-lookup-and-profile-datasets-in-adobe-customer-journey-analytics-12699?lang=ko)

