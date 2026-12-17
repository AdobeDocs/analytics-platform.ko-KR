---
title: Analysis Workspace에서 매트릭스 시각화 구성
description: 구성 요소, 표시 옵션 및 설정을 포함하여 Customer Journey Analytics Analysis Workspace에서 매트릭스 시각화를 구성하는 방법에 대해 알아봅니다.
feature: Visualizations
role: User
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
subfeature_v2:
  - id: ddf59f64-0e46-4986-a525-056acc143c70
    internal-label: Workspace visualizations
  - id: bee1d787-7e5f-52f2-a27b-db3204cbc423
    internal-label: Visualizations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: f0d52263c41937e480bca0da7f5884c49c3fec11
workflow-type: tm+mt
source-wordcount: '2077'
ht-degree: 8%
---

# 매트릭스 시각화 구성

매트릭스 시각화는 두 차원의 차원 항목이 서로 겹치거나 상호 관련되는 방식을 보여 주는 값 그리드입니다. 각 셀에는 행 차원 항목과 열 차원 항목의 교차가 표시됩니다.

![매트릭스 시각화](assets/matrix-overview.png)

## 매트릭스 개요

다음을 포함하여 매트릭스 시각화에 대한 자세한 내용은 [매트릭스 개요](/help/analysis-workspace/visualizations/matrix/matrix.md)를 참조하세요.

* 주요 기능

* 잠재적 인사이트

* 매트릭스, 자유 형식 테이블, 벤 및 분산형 시각화의 차이점

## 매트릭스 시각화 작성

1. 프로젝트에 빈 패널을 추가하고 왼쪽 레일에서 [!UICONTROL **시각화**] 아이콘을 선택한 다음 [!UICONTROL **매트릭스**] 시각화를 패널로 드래그합니다. <!-- FOLLOW-UP: add the Matrix icon before the name when it's available in help/assets/icons. -->

   또는

   [시각화 개요](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md)의 [패널에 시각화 추가](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#add-visualizations-to-a-panel) 섹션에 설명된 방법으로 매트릭스 시각화를 추가하십시오.

   <!-- add screenshot of the Matrix configuration fields -->

1. 다음 정보를 지정하여 매트릭스 시각화를 구성합니다. 예를 들어, [매트릭스 개요](/help/analysis-workspace/visualizations/matrix/matrix.md)에서 [잠재적 인사이트](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights)를 참조하십시오.

   | 필드 | 함수 |
   |---------|----------|
   | [!UICONTROL **매트릭스 형식**] | 매트릭스 시각화가 중복 카운트 또는 상관 관계 강도를 표시하는지 여부입니다. 일부 설정은 한 유형에만 사용할 수 있습니다.<ul><li>[!UICONTROL **Overlap count**]: 각 셀에는 행 차원 항목과 열 차원 항목이 겹치는 정도가 선택한 지표의 값으로 표시됩니다.</li><li>[!UICONTROL **상관 관계 강도**]: 각 셀에는 선택한 지표에 대해 시간 경과에 따라 행 차원 항목과 열 차원 항목이 얼마나 긴밀하게 트렌드되는지 표시됩니다.</li></ul><p>자세한 내용은 [중복 카운트 및 상관 관계 강도 이해](#understand-overlap-count-and-correlation-strength)를 참조하십시오.</p><!-- FOLLOW-UP: Placeholder. The field name, its options, its position in the build settings, and the default type are TBD. --> |
   | [!UICONTROL **행 차원**] | 항목이 매트릭스에서 행으로 표시되는 차원입니다. |
   | [!UICONTROL **열 차원**] | 항목이 매트릭스에 열로 표시되는 차원입니다. <p>행 차원과 열 차원 모두에 대해 동일한 차원을 선택하는 경우 매트릭스 시각화가 차원 항목을 서로 비교합니다. 예를 들어 두 차원이 모두 _장치 유형_&#x200B;인 경우 각 셀은 _휴대폰_ 및 _태블릿_&#x200B;과 같은 두 장치 유형 간에 겹치거나 상관 관계를 표시합니다. 대각선 위 값과 아래 값은 서로 대칭됩니다.</p> |
   | [!UICONTROL **지표**] | 각 셀의 행 차원 항목과 열 차원 항목의 조합에 대해 표시되는 지표입니다.<ul><li>**중복 개수:** 행 차원 항목과 열 차원 항목이 모두 있는 사람, 세션 또는 이벤트(컨테이너에 따라 다름)에 대해 지표가 계산됩니다. 개인 또는 세션 컨테이너의 경우, 여기에는 다른 차원 항목이 있는 이벤트를 포함하여 해당 개인 또는 세션의 모든 이벤트가 포함됩니다. 사용자 또는 세션 자체를 카운트하려면 _사용자_ 또는 _세션_&#x200B;을 선택하세요.</li><li>**상관 관계 강도:** 각 차원 항목에 대해 시간 경과에 따라 지표의 추세가 적용됩니다.</li></ul><p>자세한 내용은 [중복 카운트 및 상관 관계 강도 이해](#understand-overlap-count-and-correlation-strength)를 참조하십시오.</p> |
   | [!UICONTROL **컨테이너**]<p>중복 카운트에만 사용 가능</p> | 행 차원 항목과 열 차원 항목 간의 겹침 범위를 결정하는 컨테이너입니다. 각 셀은 두 차원 항목이 모두 있는 사람, 세션 또는 이벤트의 세그먼트처럼 작동하며 해당 세그먼트에 대해 선택한 지표의 값을 표시합니다. (컨테이너 이름이 아래 표시된 기본 이름과 다른 경우, 데이터 보기에서 사용자 정의된 것입니다.)<ul><li>**사용자:**(기본값) 동일한 사용자가 순서 및 세션 수에 관계없이 행 차원 항목과 열 차원 항목이 모두 있을 때 겹칩니다. (예: 동일한 사람이 보거나 구매한 제품)</li><li>**세션:** 행 차원 항목과 열 차원 항목이 모두 같은 세션에서 임의 순서로 겹치는 경우 겹칩니다. (예: 동일한 세션에서 본 제품)</li><li>**이벤트:** 행 차원 항목과 열 차원 항목이 모두 동일한 이벤트에서 발생할 때 겹칩니다. 예를 들어 동일한 주문으로 구매한 제품이 있습니다.</li></ul><!-- SME CHECK: Person container behavior was confirmed in the UI (Dec 7, 2026). Confirm Session and Event container behavior. --> |

1. (선택 사항) 행 또는 열로 표시되는 차원 항목을 선택합니다. 기본적으로 매트릭스 시각화는 선택한 지표에 대해 가장 높은 값을 갖는 차원 항목을 보여 줍니다. 특정 차원 항목을 대신 표시하거나 검색과 일치하는 차원 항목만 표시하려면 다음을 수행합니다.

   1. [!UICONTROL **행 차원**] 필드 또는 [!UICONTROL **열 차원**] 필드 옆의 **필터** 아이콘 ![필터](/help/assets/icons/Filter.svg)을(를) 선택합니다. 차원을 선택하면 아이콘이 표시됩니다. _일_ 또는 _주_&#x200B;와 같은 시간 차원에는 사용할 수 없습니다.

   1. [!UICONTROL **검색**] 대화 상자에서 [!UICONTROL **검색 단어 또는 구**]&#x200B;에 단어 또는 구를 입력합니다.

      두 개 이상의 기준으로 검색하거나 특정 차원 항목을 항상 제외하려면 [!UICONTROL **고급 표시**]&#x200B;를 선택합니다. 고급 옵션은 자유 형식 테이블을 필터링할 때와 동일합니다. 자세한 내용은 [테이블에 단순 또는 고급 필터링 적용](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md#apply-simple-or-advanced-filtering-to-a-table)을 참조하십시오.

      특정 차원 항목을 표시하려면 각 차원 항목에 대해 하나의 [!UICONTROL **같음**] 기준을 추가한 다음 [!UICONTROL **일치**]&#x200B;에 대해 [!UICONTROL **조건이 충족되는 경우**]&#x200B;을 선택하십시오.

   1. [!UICONTROL **적용**]&#x200B;을 선택합니다.

   <!-- SME CHECK: Does Row limit still apply to the dimension items that match the search (for example, 15 matches show only the top 10)? Is there a column limit (a built Matrix showed 10 rows but 9 columns)? The Include unspecified (none) check box appeared unavailable in the Search dialog; when is it available? Does the Filter icon change to show that a search is applied? -->

1. (선택 사항) 다음 설정을 변경합니다.

   | 필드 | 함수 |
   |---------|----------|
   | [!UICONTROL **행 제한**] | 매트릭스 시각화에 표시되는 최대 행 수입니다. 기본값은 10이고 최대값은 25입니다. |
   | [!UICONTROL **중복 팔레트**]<p>중복 카운트에만 사용 가능</p> | [겹침 개수](#understand-overlap-count-and-correlation-strength)를 표시하는 셀의 색 눈금. |
   | [!UICONTROL **상관 관계 팔레트**]<p>상관 관계 강도에만 사용 가능</p> | [상관 관계 강도](#understand-overlap-count-and-correlation-strength)를 표시하는 셀의 색상 비율입니다. 음수 및 양수 상관 관계는 서로 다른 색상을 사용합니다. |
   | [!UICONTROL **상관 관계 세부 기간**]<p>상관 관계 강도에만 사용 가능</p> | [상관 관계 강도](#understand-overlap-count-and-correlation-strength)를 계산하는 데 사용되는 시간 세부기간입니다. 기본적으로 패널 날짜 범위와 가장 일치하는 세부 기간이 선택됩니다. 다른 세부기간을 선택할 수 있습니다. <p>다음 세부 기간을 사용할 수 있습니다.</p><ul><li>[!UICONTROL **시간**]: 7일 이내의 날짜 범위에 대한 기본값</li><li>[!UICONTROL **일**]: 7일 이상, 최대 3개월 범위의 기본값</li><li>[!UICONTROL **주**]: 날짜 범위의 기본값은 3개월 이상, 최대 1년입니다.</li><li>[!UICONTROL **개월**]: 1년 이상의 날짜 범위에 대한 기본값</li></ul><p>세부기간이 상관 관계에 미치는 영향에 대한 자세한 내용은 [중복 카운트 및 상관 관계 강도 이해](#understand-overlap-count-and-correlation-strength)를 참조하십시오.</p><!-- SME CHECK: The SME said on Dec 4, 2026 that this setting will be a drop-down list where users choose the granularity, with a default based on the panel date range (the prototype set it automatically). The SME is confirming which granularity options will be available. Also confirm the default for each date range (the thresholds in this list are a best guess; a 14-day panel date range used Day in the prototype), and whether a granularity that you select changes if you later change the panel date range. --> |
   | [!UICONTROL **대각선 셀 값**] | 매트릭스 시각화가 차원 항목과 만나는 셀을 표시하는 방법입니다. 이 설정은 행 차원과 열 차원이 동일한 경우에만 사용할 수 있습니다.<ul><li>**[!UICONTROL 표시]:**&#x200B;은(는) 값을 표시합니다.</li><li>**[!UICONTROL 대시]:**&#x200B;이(가) 값 대신 대시를 표시합니다.</li><li>**[!UICONTROL Blank]:** 셀을 비워 둡니다.</li></ul> |

1. [!UICONTROL **빌드**]&#x200B;를 선택합니다.

   <!-- add screenshot -->

1. 다음 섹션을 계속합니다. [중복 카운트 및 상관 관계 강도 이해](#understand-overlap-count-and-correlation-strength).

## 중복 카운트 및 상관 관계 강도 이해

<!-- FOLLOW-UP: This popover was written for the info icon on the overlap/correlation toggle, which was removed. Confirm where the info icon appears now (for example, next to the Matrix type field in the build settings). -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_overlap_correlation"
>title="중복 수와 상관관계 강도 비교"
>abstract="<p>**Overlap count**&#x200B;은(는) 행 차원 항목과 열 차원 항목이 모두 있는 사람, 세션 또는 이벤트(컨테이너에 따라 다름)에 대해 선택한 지표의 값입니다. 사람 및 세션의 경우 해당 두 차원 항목이 있는 이벤트뿐만 아니라 모든 이벤트가 여기에 포함됩니다.</p><p>**상관 관계 강도**&#x200B;는 지표에 대해 시간이 지남에 따라 두 차원 항목이 함께 이동하는 정도를 -1에서 +1까지 선형적으로 측정한 상관 관계입니다. +1의 값은 함께 오르락내리락 하는 것을 의미하고, 0은 관계가 없음을 의미하며, -1은 반대 방향으로 움직이는 것을 의미합니다. 상관관계 강도는 중첩과 별도로 계산되므로, 중첩이 적은 차원 항목은 여전히 강한 상관관계를 가질 수 있습니다.</p>"

<!-- markdownlint-enable MD034 -->

[매트릭스 시각화를 빌드](#build-a-matrix-visualization)할 때 [!UICONTROL **매트릭스 유형**] 필드에 중복 계산 또는 상관 관계 강도를 표시할지 여부를 선택합니다.

* [!UICONTROL **겹치기 개수**]: 선택한 컨테이너 내에서 각 행 차원 항목과 각 열 차원 항목이 겹치는 정도를 표시합니다. 각 셀에는 행 차원 항목과 열 차원 항목이 모두 있는 사람, 세션 또는 이벤트(컨테이너에 따라 다름)에 대해 선택한 지표의 값이 표시됩니다. 개인 또는 세션 컨테이너의 경우, 여기에는 다른 차원 항목이 있는 이벤트를 포함하여 해당 개인 또는 세션의 모든 이벤트가 포함됩니다. 겹치는 것으로 카운트할 사람, 세션 또는 이벤트를 변경하려면 [!UICONTROL **Container**] 설정을 변경하십시오. 자세한 내용은 [매트릭스 시각화 만들기](#build-a-matrix-visualization)를 참조하십시오.

* [!UICONTROL **상관 관계 강도**]: 각 행 차원 항목과 각 열 차원 항목이 선택한 지표에 대한 패널 날짜 범위 동안 -1에서 +1까지의 선형 상관 관계로 함께 이동하는 정도를 표시합니다. 값이 +1이면 두 차원 항목이 항상 함께 상승하고 하락함을 의미하고, 0이면 관계가 없음을 의미하며, -1이면 항상 반대 방향으로 이동함을 의미합니다. 상관 강도는 중첩과 별도로 계산되므로, 중첩이 적은 차원 항목은 여전히 강한 상관을 가질 수 있다. <!-- SME CHECK: Confirm that the linear correlation is Pearson. -->

  상관 관계는 [!UICONTROL **상관 관계 세부 기간**] 설정에서 선택한 시간 세부 기간을 사용하여 계산되며, 이는 결과에 영향을 줄 수 있습니다. 예를 들어 일별 데이터는 일반적으로 월별 데이터보다 더 많이 변동하므로 동일한 두 차원 항목은 일 세부 기간에는 더 약한 상관 관계를 나타내고 월 세부 기간에는 더 강한 상관 관계를 나타낼 수 있습니다. 기본적으로 세부 기간은 패널 날짜 범위를 기반으로 하므로 날짜 범위를 변경하면 상관 관계 강도도 변경될 수 있습니다. 다른 세부 기간에서 상관 관계를 보려면 [!UICONTROL **상관 관계 세부 기간**] 설정을 변경하십시오. 자세한 내용은 [매트릭스 설정 편집](#edit-the-matrix-settings)을 참조하세요.

매트릭스 시각화의 오른쪽 위 모서리에 있는 범례는 색상 스케일을 표시합니다. 겹치기 횟수의 경우 낮음에서 높음, 상관 관계의 경우 음수(-1)에서 양수(+1)입니다.

예를 들어, [매트릭스 개요](/help/analysis-workspace/visualizations/matrix/matrix.md)에서 [잠재적 인사이트](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights)를 참조하십시오.

## 인사이트 보기

<!-- FOLLOW-UP: Draft based on a prototype screenshot. Add a screenshot of the insight card. -->

매트릭스 시각화 하단에 있는 insight 카드는 매트릭스 데이터의 주목할 만한 패턴에 대해 설명합니다.

<!-- SME CHECK: How are insights generated (AI)? What does the label on the card (such as ABSOLUTE) mean, and what other labels are there? Do the insights differ between the Overlap count and Correlation strength views? Are they updated when you change the settings or the panel date range? Can you hide the card? Are any permissions, entitlements, or AI settings required? -->

인사이트를 보려면 다음 작업을 수행하십시오.

1. 매트릭스 시각화에서 시각화 하단에 있는 insight 카드를 봅니다.

1. insight 카드의 화살표를 사용하여 사용 가능한 통찰력을 페이징합니다.

## 매트릭스 설정 편집

매트릭스 시각화를 작성한 후 매트릭스 유형, 차원, 지표 또는 컨테이너와 같은 설정을 변경할 수 있습니다.

매트릭스 설정을 편집하려면:

1. 매트릭스 시각화에서 시각화 상단에 있는 자막 옆에 있는 **편집** 아이콘 ![편집](/help/assets/icons/Edit.svg)을 선택합니다. 부제에는 지표 및 차원과 같은 현재 설정이 요약되어 있습니다.

1. [매트릭스 시각화 만들기](#build-a-matrix-visualization)에 설명된 설정을 변경합니다.

1. [!UICONTROL **빌드**]&#x200B;를 선택합니다.

<!-- SME CHECK: Confirm that the Edit icon reopens the build settings. Can you change the Matrix type when you edit the settings (the writer assumes yes), or do you need to build a new Matrix visualization? -->

## 트렌드 데이터 보기

[선 시각화](/help/analysis-workspace/visualizations/line.md)에서 셀에 대한 트렌드 데이터를 볼 수 있습니다. 라인 시각화는 패널 날짜 범위 동안 선택한 지표가 변경되는 방식을 보여 줍니다. 표시되는 선은 행렬에 [겹침 개수 또는 상관 관계 강도](#understand-overlap-count-and-correlation-strength)가 표시되는지 여부에 따라 다릅니다.

트렌드 데이터를 보려면 다음을 수행합니다.

1. 매트릭스 시각화에서 트렌드 데이터를 보려는 셀을 마우스 오른쪽 버튼으로 클릭합니다.

1. [!UICONTROL **트렌드**]&#x200B;를 선택합니다.

   라인 시각화가 매트릭스 시각화 위의 패널에 추가됩니다.

   * [!UICONTROL **중복 개수**]: 한 줄에 행 차원 항목과 열 차원 항목으로 모두 필터링된 선택한 지표가 표시됩니다.

   * [!UICONTROL **상관 관계 강도**]: 행 차원 항목과 열 차원 항목에 대해 각각 하나씩, 두 줄에 선택한 지표가 표시됩니다. 라인을 비교하여 두 차원 항목이 얼마나 밀접하게 함께 트렌드되는지 확인합니다.

   <!-- SME CHECK: Does the overlap count filter use the Matrix container? Is the time granularity the panel default or the Correlation granularity? Can you select multiple cells? Is the option available for diagonal cells? -->

## 벤 시각화에서 겹침 보기

[벤 시각화](/help/analysis-workspace/visualizations/venn.md)에서 셀에 대한 행 차원 항목과 열 차원 항목 간의 겹침을 볼 수 있습니다.

행렬 시각화 또는 벤 시각화를 사용할 시기에 대한 자세한 내용은 [행렬 개요](/help/analysis-workspace/visualizations/matrix/matrix.md)에서 [행렬, 자유 형식 테이블, 벤 또는 산포 시각화 중 선택](/help/analysis-workspace/visualizations/matrix/matrix.md#choose-between-matrix-freeform-table-venn-or-scatter-visualizations)을 참조하십시오.

벤 시각화에서 겹침을 보려면 다음을 수행합니다.

1. Matrix 시각화에서 겹쳐 표시할 셀을 마우스 오른쪽 단추로 클릭합니다.

1. [!UICONTROL **Venn에 표시**]&#x200B;를 선택합니다.

   벤 시각화가 패널에 추가됩니다. 한 원은 행 차원 항목을 나타내고 다른 원은 열 차원 항목을 나타냅니다. 벤 시각화는 매트릭스 시각화와 동일한 지표를 사용합니다. <!-- SME CHECK: Where is the Venn visualization added? Are segments created for each dimension item, and do they use the Matrix container? Is the option available for diagonal cells and in the Correlation strength view? -->

## 분류 적용

다른 차원으로 셀에 대한 데이터를 분류하여 셀 값에 기여하는 차원 항목을 확인할 수 있습니다.

분류를 적용하려면:

1. Matrix 시각화에서 분류를 적용할 셀을 마우스 오른쪽 단추로 클릭합니다.

1. [!UICONTROL **분류**]&#x200B;를 선택합니다.

1. 분류에 사용할 차원을 선택합니다.

   분류 차원에 대한 상위 차원 항목은 새 자유 형식 테이블에 표시됩니다. <!-- SME CHECK: Where is the table added? Does the breakdown use the Matrix metric and container? Can you select multiple cells? Is the option available for diagonal cells and in the Correlation strength view? -->

## 세그먼트 만들기

셀의 행 차원 항목 및 열 차원 항목을 기반으로 하는 세그먼트를 만들 수 있습니다. 세그먼트가 만들어지면 Analysis Workspace의 어디에서나 사용할 수 있습니다.

<!-- SME CHECK: Is the segment definition the row dimension item AND the column dimension item? Does it use the Matrix container (Person, Session, or Event)? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Confirm the exact menu label. -->

세그먼트를 만들려면 다음을 수행합니다.

1. 매트릭스 시각화에서 세그먼트를 만드는 데 사용할 셀을 마우스 오른쪽 버튼으로 클릭합니다.

1. [!UICONTROL **세그먼트 만들기**]&#x200B;를 선택합니다.

   세그먼트 빌더 가 열립니다. [!UICONTROL **정의**] 섹션에서 세그먼트 정의는 선택한 셀의 행 차원 항목 및 열 차원 항목을 기반으로 만들어집니다.

1. 세그먼트 제목을 지정하고 다른 변경 사항을 적용합니다. 세그먼트 만들기에 대한 자세한 내용은 [세그먼트 빌더](/help/components/segments/seg-builder.md)를 참조하십시오.

1. 세그먼트를 저장하려면 [!UICONTROL **저장**]&#x200B;을 선택합니다.

## 대상자 만들기

셀에 대한 행 차원 항목 및 열 차원 항목을 기반으로 셀에 포함된 사람들의 대상을 만들 수 있습니다.

<!-- SME CHECK: Does the audience definition use the row dimension item AND the column dimension item, and the Matrix container? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Does the Journey canvas note about calculated metrics and summary dataset metrics apply here? Confirm the exact menu label. -->

대상자를 만들려면 다음을 수행합니다.

1. Matrix 시각화에서 대상을 만들 셀을 마우스 오른쪽 버튼으로 클릭합니다.

1. [!UICONTROL **대상 만들기**]&#x200B;를 선택합니다.

1. [대상 만들기 및 게시](/help/components/audiences/publish.md)에 설명된 대로 대상을 만들고 게시합니다.


