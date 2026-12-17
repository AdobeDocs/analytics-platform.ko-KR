---
title: Analysis Workspace의 매트릭스 시각화 개요
description: 표시되는 내용, 사용 시기 및 다른 시각화와 비교하는 방법을 포함하여 Customer Journey Analytics Analysis Workspace의 매트릭스 시각화에 대해 알아봅니다.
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
source-wordcount: '1816'
ht-degree: 1%
---

# 매트릭스 개요 {#matrix-overview}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_button"
>title="매트릭스"
>abstract="선택한 지표를 기반으로 두 차원의 차원 항목이 어떻게 겹치거나 상호 연관되는지 보여 줍니다."

<!-- markdownlint-enable MD034 -->

Analysis Workspace의 매트릭스 시각화를 사용하면 두 차원의 차원 항목이 서로 겹치거나 상호 관련되는 방식을 볼 수 있습니다.

한 차원에 대한 Dimension 항목은 행(Y축)으로 표시되고, 다른 차원에 대한 차원 항목은 열(X축)으로 표시됩니다. 교차하는 각 셀에는 선택한 지표를 기반으로 중복 데이터 또는 상관 관계 데이터가 표시됩니다.

예를 들어 다음 매트릭스 시각화는 국가 코드별로 장치 이름에 대한 이벤트의 겹침 수를 보여 줍니다.

* Dimension 1 (행 차원): 장치 이름

* Dimension 2 (열 차원): 국가 코드

* 지표: 이벤트

![매트릭스 개요](assets/matrix-overview.png)

## 주요 기능

* **서로 다른 두 차원 비교**: 한 차원의 차원 항목이 다른 차원의 차원 항목과 어떻게 관련되는지 확인하십시오.

* **차원을 자신과 비교**: 같은 차원의 차원 항목이 서로 어떻게 관련되는지 확인하십시오.

* **비교할 차원 항목을 선택하십시오**: 기본적으로 지표 값이 가장 높은 차원 항목이 매트릭스에 포함됩니다. 또는 비교할 특정 차원 항목을 검색할 수 있습니다. 자세한 내용은 [매트릭스 시각화 만들기](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)를 참조하십시오.

* **Overlap**: 행 차원 항목과 열 차원 항목을 모두 포함하는 사람, 세션 또는 이벤트에 대해 선택한 지표의 값을 확인합니다. 자세한 내용은 [중복 카운트 및 상관 관계 강도 이해](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength)를 참조하십시오.

* **상관 관계**: 차원 항목이 -1(항상 반대 방향으로 이동)에서 +1(항상 함께 이동)의 비율로 함께 트렌드하는 정도를 확인하십시오. 자세한 내용은 [중복 카운트 및 상관 관계 강도 이해](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength)를 참조하십시오.

* **열 지도 색**: 셀 색상은 겹침이 높은지 낮은지, 또는 상관 관계가 양수인지 또는 음수인지, 얼마나 강한지 보여 줍니다. 겹침 및 상관 관계에는 별도의 색상 팔레트가 있습니다. 자세한 내용은 [중복 카운트 및 상관 관계 강도 이해](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength)를 참조하십시오.

## 잠재적 인사이트

### 겹치기

선택한 컨테이너에서 차원 항목이 함께 발생하는 위치를 찾기 위해 매트릭스 시각화를 작성할 때 [!UICONTROL **중복 개수**]&#x200B;를 선택합니다.

| 인사이트 | 예 | 매트릭스 구성 |
|---------|----------|---------|
| 함께 구매하거나 조회한 제품을 분석합니다. | <ul><li>어떤 제품들이 같은 순서로 같이 구매되나요?</li><li>동일한 사용자가 어떤 제품을 조합하여 보거나 장바구니에 추가하거나 구매합니까?</li></ul> | 예를 들어 [매트릭스 시각화를 구성](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)할 때 다음 구성 요소와 값을 사용하여 같은 순서로 함께 구매된 제품을 확인할 수 있습니다.<ul><li>[!UICONTROL **매트릭스 형식**]: [!UICONTROL **중복 개수**]</li><li>[!UICONTROL **행 차원**]: _제품 이름_</li><li>[!UICONTROL **열 차원**]: _제품 이름_</li><li>[!UICONTROL **지표**]: _주문_</li><li>[!UICONTROL **컨테이너**]: [!UICONTROL **이벤트**]</li></ul><p>각 셀에는 두 제품이 모두 포함된 주문 수가 표시됩니다.</p><p>같은 사람이 상호 작용하는 제품 쌍을 보려면 지표로 _사람_&#x200B;을 사용하고 컨테이너로 [!UICONTROL **사람**]&#x200B;을 사용합니다. 각 셀에는 한 제품을 보고 다른 제품을 구입하는 등 모든 이벤트에 두 제품을 모두 보유한 사람의 수가 표시됩니다.</p> |
| 크로스 채널 행동을 분석합니다. | <ul><li>마케팅 채널의 각 조합에서 얼마나 많은 사람들이 왔습니까?</li><li>동일한 세션 내에서 장치 또는 데이터 소스의 각 조합(예: 휴대폰 및 태블릿 모두)을 사용하는 사람은 몇 명입니까?</li></ul> | 예를 들어 [매트릭스 시각화를 구성](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)할 때 다음 구성 요소와 값을 사용하여 각 마케팅 채널 조합에서 얻은 사람 수를 확인할 수 있습니다.<ul><li>[!UICONTROL **매트릭스 형식**]: [!UICONTROL **중복 개수**]</li><li>[!UICONTROL **행 차원**]: _마케팅 채널_</li><li>[!UICONTROL **열 차원**]: _마케팅 채널_</li><li>[!UICONTROL **지표**]: _사람_</li><li>[!UICONTROL **컨테이너**]: [!UICONTROL **개인**]</li></ul><p>각 셀에는 두 마케팅 채널에서 모두 온 사람의 수가 표시됩니다.</p><p>다음 구성 요소 및 값을 사용하여 동일한 세션 내에서 장치 또는 데이터 소스의 각 조합을 사용하는 사용자 수를 확인할 수 있습니다(예: 휴대폰 및 태블릿 모두).</p> <ul><li>[!UICONTROL **매트릭스 형식**]: [!UICONTROL **중복 개수**]</li><li>[!UICONTROL **행 차원**]: _장치_</li><li>[!UICONTROL **열 차원**]: _장치_</li><li>[!UICONTROL **지표**]: _사람_</li><li>[!UICONTROL **컨테이너**]: [!UICONTROL **세션**]</li></ul> <p>각 셀에는 동일한 세션에서 두 장치를 모두 사용한 사람의 수가 표시됩니다.</p> |
| 두 차원에 걸친 패턴과 간격을 찾아라. | <ul><li>어떤 캠페인이 일부 지역에서는 성과가 좋지만 다른 지역에서는 성과가 없습니까?</li><li>각 장치 유형에서 가장 성과가 좋은 콘텐츠 유형은 무엇입니까?</li></ul> | 예를 들어 [매트릭스 시각화를 구성](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)할 때 다음 구성 요소와 값을 사용하여 일부 지역에서는 성과가 좋지만 다른 지역에서는 성과가 없는 캠페인을 확인할 수 있습니다.<ul><li>[!UICONTROL **매트릭스 형식**]: [!UICONTROL **중복 개수**]</li><li>[!UICONTROL **행 차원**]: _캠페인_</li><li>[!UICONTROL **열 차원**]: _지역_</li><li>[!UICONTROL **지표**]: _주문_</li><li>[!UICONTROL **컨테이너**]: [!UICONTROL **세션**]</li></ul><p>각 셀에는 캠페인과 지역을 모두 포함한 세션의 주문이 표시됩니다. 캠페인 행의 셀을 비교하여 캠페인의 성과가 좋은 지역이나 나쁜 지역을 확인합니다.</p> |

{style="table-layout:auto"}

### 상관 관계

추세선이 함께 또는 반대 방향으로 이동하는 차원 항목을 찾으려면 매트릭스 시각화를 만들 때 [!UICONTROL **상관 관계 강도**]&#x200B;를 선택하십시오. 시각화에서 아무 셀이나 마우스 오른쪽 단추로 클릭하여 [트렌드 데이터를 보기](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#view-trend-data)할 수 있습니다.

| 인사이트 | 예 | 매트릭스 구성 |
|---------|----------|---------|
| [Adobe Marketing Campaign Analytics](https://experienceleague.adobe.com/en/docs/marketing-campaign-analytics/using/overview)에서 사용하는 지출 데이터와 같은 채널별 마케팅 지출을 비교합니다. | <ul><li>어떤 마케팅 채널이 트렌드를 따라 지출액을 함께 표시합니까? 이렇게 하면 TV와 유료 사회 지출이 모두 휴가 캠페인 동안 증가하는가? 와 같은 질문을 이해하는 데 도움이 될 수 있습니다.</li><li>다른 채널과 독립적으로 또는 반대 방향으로 움직이는 지출이 있는 채널은 무엇입니까? 이것은 여러분이 예산을 TV에서 유료 사교로 바꿀 때, TV가 유료 사회 지출이 증가할 때 소비하는 감소와 같은 질문을 이해하는 데 도움이 될 수 있습니다.</li></ul> | 예를 들어 [매트릭스 시각화를 구성](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)할 때 다음 구성 요소와 값을 사용하여 함께 트렌드를 이루는 지출 금액이 있는 마케팅 채널을 확인할 수 있습니다.<ul><li>[!UICONTROL **매트릭스 형식**]: [!UICONTROL **상관 관계 강도**]</li><li>[!UICONTROL **행 차원**]: _마케팅 채널_</li><li>[!UICONTROL **열 차원**]: _마케팅 채널_</li><li>[!UICONTROL **지표**]: _지출_</li></ul><p>각 셀에서는 -1에서 +1까지 두 마케팅 채널 트렌드를 함께 확인하는 데 얼마나 많은 비용을 지출하는지 보여 줍니다.</p> |
| 페이지 또는 제품의 트렌드를 비교합니다. | <ul><li>어떤 페이지에 함께 트렌드를 표시하는 페이지 보기가 있습니까? 이렇게 하면 출시 후 새 제품 페이지에 대한 페이지 보기가 증가하면 제품의 FAQ 페이지에 대한 페이지 보기도 증가합니까? 와 같은 질문을 이해하는 데 도움이 될 수 있습니다.</li><li>어떤 제품들이 그와 같은 경향을 보이고 있고, 어떤 제품들이 그와 반대 방향으로 가고 있습니까? 이렇게 하면 새 모델의 판매량이 증가하면 이전 모델의 판매량이 감소하는지 등의 질문을 이해하는 데 도움이 될 수 있습니다.</li></ul> | 예를 들어 [매트릭스 시각화를 구성](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)할 때 다음 구성 요소와 값을 사용하여 함께 트렌드를 이루는 페이지 보기 수가 있는 페이지를 확인할 수 있습니다.<ul><li>[!UICONTROL **매트릭스 형식**]: [!UICONTROL **상관 관계 강도**]</li><li>[!UICONTROL **행 차원**]: _페이지_</li><li>[!UICONTROL **열 차원**]: _페이지_</li><li>[!UICONTROL **지표**]: _페이지 보기 수_</li></ul><p>각 셀에는 -1부터 +1까지 두 페이지에 대한 페이지 보기 수가 함께 트렌드하는 정도가 표시됩니다.</p> |
| 계절성 또는 캠페인과 같은 공유된 외부 영향을 찾습니다. Dimension 항목은 거의 함께 발생하지 않을 때에도 함께 트렌드를 표시할 수 있습니다. | <ul><li>좀처럼 함께 사지 않는데 매출이 오르락 내리락 하는 상품은? 이것은 여러분이 여름에 자외선 차단제와 수영복의 판매가 모두 증가하는가? 와 같은 질문을 이해하는 데 도움을 줄 수 있다.</li></ul> | 예를 들어 [매트릭스 시각화를 구성](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)할 때 다음 구성 요소와 값을 사용하여 매출이 함께 상승하고 하락하는 제품을 확인할 수 있습니다.<ul><li>[!UICONTROL **매트릭스 형식**]: [!UICONTROL **상관 관계 강도**]</li><li>[!UICONTROL **행 차원**]: _제품 이름_</li><li>[!UICONTROL **열 차원**]: _제품 이름_</li><li>[!UICONTROL **지표**]: _매출_</li></ul><p>각 셀에는 -1에서 +1까지 두 제품의 매출액이 얼마나 긴밀하게 일치하는지 표시됩니다. 함께 사는 경우가 거의 없는 상품 간의 강한 상관관계는 계절성 등 외부적 영향의 공유를 가리킬 수 있다.</p> |

{style="table-layout:auto"}

<!-- SME CHECK: The SME said that marketing spend by channel (for Marketing Campaign Analytics) is one of the main use cases. Where does the spend data come from (such as summary data), and which metric and dimension do users typically choose (the table uses Marketing Channel and Spend as placeholders)? Is there a reason to call out, such as channels whose spend moves together being hard to separate in a mix model? Marketing Campaign Analytics spend data is often weekly. Should the doc tell users to select Week or a coarser Correlation granularity for spend data to correlate meaningfully? -->

## 매트릭스, 자유 형식 테이블, 벤 또는 분산형 시각화 중에서 선택합니다.

매트릭스 시각화는 [자유 형식 테이블에서 여러 차원 열을 사용](/help/analysis-workspace/visualizations/freeform-table/freeform-table-multidimensions.md), [벤 시각화](/help/analysis-workspace/visualizations/venn.md) 및 [분산 시각화](/help/analysis-workspace/visualizations/scatterplot.md)와 유사합니다. 이러한 시각화는 모두 구성 요소가 서로 관련되는 방식을 보여 주지만 사용하는 구성 요소와 결과를 표시하는 방식은 다릅니다.

### 각 시각화를 사용해야 하는 경우

분석에 가장 적합한 시각화를 선택합니다.

| 시각화 | 사용 시기 |
| --- | --- |
| **매트릭스** | 주어진 지표에 대해 함께 트렌드되는 간격 및 차원 항목을 포함하여 한 차원의 각 차원 항목이 다른 차원의 각 차원 항목과 어떻게 관련되는지 확인하십시오.<p>![2개 차원의 차원 항목 그리드를 표시하는 매트릭스 시각화](assets/matrix-overview.png){width="600"}</p> |
| **여러 차원 열이 있는 자유 형식 테이블** | 최대 5개의 차원을 자유 형식 테이블에 별도의 열로 추가할 수 있습니다. 표의 동일한 행에 표시되는 Dimension 항목이 연결됩니다. 연결된 각 차원 항목에 대한 지표 데이터를 보려면 테이블에 임의 개수의 지표를 추가합니다. 연결된 차원 항목에 분류를 필터링, 정렬 및 추가합니다.<p>![여러 차원 열이 있는 자유 형식 테이블. 여기서 각 행은 각 차원의 차원 항목 하나를 결합합니다.](../freeform-table/assets/multi-dim-example.png){width="600"}</p> |
| **벤** | 단일 지표의 경우 최대 3개의 세그먼트 겹침을 봅니다.<p>3개 세그먼트가 겹치는 것을 보여 주는 ![벤 시각화](../assets/venn.png){width="600"}</p> |
| **산포도** | 두 개 또는 세 개의 지표에서 차원 항목을 비교하여 패턴과 이상치를 찾습니다.<p>![2개 지표로 차원 항목을 그래프로 표시하는 분산형 시각화](../assets/scatter.png){width="600"}</p> |

{style="table-layout:auto"}

### 차이점 이해

<!-- SME CHECK: Confirm the Matrix cells: segments can't be used as rows or columns. Container row: confirm that freeform combinations are based on the dimension items that apply to each event. -->

| 함수 | 매트릭스 | 자유 형식 테이블의 여러 차원 열 | 벤 | 분산 |
| --- | --- | --- | --- | --- |
| **사용된 구성 요소** | 2차원, 1지표<p>2개 차원 또는 1개 차원의 차원 항목을 자신과 비교합니다.</p> | 최대 5개 차원(지표 수 제한 없음)<p>동일한 행에 표시되는 Dimension 항목은 연결되어 단일 차원 항목처럼 동작합니다. 연결된 행은 해당 지표 값으로 비교됩니다.</p> | 최대 3개 세그먼트, 1개 지표<p>세그먼트 간의 겹침을 비교합니다.</p> | 차원 1개, 지표 최대 3개<p>지표 간에 차원 항목을 비교합니다.</p> |
| **컨테이너** | 시각화에 설정된 값: 개인(기본값), 세션 또는 이벤트<p>Dimension 항목은 동일한 개인, 동일한 세션 또는 동일한 이벤트에 둘 다 있는 경우에만 겹칩니다. 개인 및 세션의 경우 차원 항목은 모든 시퀀스에서 발생할 수 있습니다. 각 셀은 컨테이너 내에 두 차원 항목을 모두 포함하는 세그먼트처럼 작동합니다.</p><p>중복 카운트에만 사용할 수 있습니다.</p> | 컨테이너 설정 없음<p>각 행은 동일한 이벤트에 적용되는 차원 항목을 결합합니다. 선택하는 지표(예: 사람 또는 세션)는 카운트되는 항목을 결정합니다.</p> | 각 세그먼트에서 설정<p>각 세그먼트는 고유한 [컨테이너](/help/components/segments/seg-overview.md#containers)(개인, 세션 또는 이벤트)를 사용합니다. 지표는 각 겹침에서 계산되는 항목을 결정합니다.</p> | 컨테이너 설정 없음<p>선택하는 지표는 계산되는 항목을 결정합니다.</p> |
| **레이아웃** | 피벗 테이블과 유사한 그리드<p>한 차원의 Dimension 항목은 행이고 다른 차원의 차원 항목은 열입니다.</p> | 목록<p>각 행은 각 차원 열의 하나의 차원 항목을 결합합니다.</p> | 겹치는 원 | X축 및 Y축의 점 |
| **겹침 표시** | 예<p>행의 각 차원 항목과 열의 각 차원 항목 간의 겹침을 표시합니다.</p><p>매트릭스를 작성할 때 **[!UICONTROL 중복 개수]**&#x200B;를 선택합니다.</p> | 예<p>행당 하나의 조합인 각 차원 항목 조합에 대한 지표를 표시합니다.</p> | 예<p>세그먼트 간의 겹침을 표시합니다.</p> | 아니요 |
| **상관 관계 표시** | 예, 차원 항목 사이<p>차원 항목이 시간 경과에 따라 -1(반대 방향)에서 +1(함께)로 비슷한 방식으로 보여지는 트렌드를 보여줍니다.</p><p>매트릭스를 작성할 때 **[!UICONTROL 상관 관계 강도]**&#x200B;를 선택하십시오.</p> | 아니요 | 아니요 | 예, 지표 간<p>지표가 서로 관련되는 방식을 보여 줍니다. 각 점은 최대 3개의 지표로 표시되는 차원 항목입니다.</p> |

{style="table-layout:auto"}

