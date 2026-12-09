---
title: 데이터 피드의 세그멘테이션
description: Customer Journey Analytics 데이터 피드에 세그먼트를 적용하는 방법과 날짜 범위 및 30일 처리 기간이 세그먼트 자격에 미치는 영향을 알아봅니다.
keywords: 클릭스트림, 데이터 피드, 데이터피드, 세그먼테이션, 세그먼트, 날짜 범위
feature: Components
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 3ac48685b2139425c9954b4edc4b911296ee7cb9
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---

# 데이터 피드의 세그멘테이션

{{release-limited-testing}}

Customer Journey Analytics의 데이터 피드는 세그먼테이션을 지원하므로 각 피드 배달에 포함된 행을 필터링할 수 있습니다. 데이터 보기 수준, 피드 수준 또는 둘 다에서 세그먼트를 적용할 수 있습니다.

## 세그먼트가 적용되는 위치

다음 두 위치에서 데이터 피드에 세그먼트를 적용할 수 있습니다.

- **데이터 보기**: 데이터 보기에서 구성된 세그먼트로, 해당 데이터 보기를 사용하는 모든 피드에 적용됩니다.
- **데이터 피드**: 데이터 보기 세그먼트 외에 개별 피드에 직접 적용되는 세그먼트입니다.

두 세그먼트가 모두 구성된 경우 Customer Journey Analytics은 두 세그먼트를 모두 충족하는 행만 피드 출력에 포함됩니다.

## 날짜 범위를 포함하는 세그먼트

데이터 피드 내에 날짜 범위를 포함하는 세그먼트를 사용할 수 있습니다. 그러나 각 게재는 항상 피드의 빈도 창(1시간 또는 하루)에 이벤트를 포함합니다. 세그먼트에 날짜 범위가 포함되어 있는 경우 기간 자체를 이동하거나 확장하지 않고 빈도 창 내의 행을 필터링합니다.

이는 날짜 범위를 포함하는 세그먼트를 적용하면 세그먼트의 날짜 범위와 일치하도록 활성 보고 기간이 변경되는 Analysis Workspace과 다릅니다.

## 세그먼트 자격 및 처리 창

개인 또는 세션 컨테이너를 사용하는 세그먼트의 경우, 자격은 빈도 창뿐만 아니라 처리 창의 이벤트에 의해 결정됩니다. 처리 기간은 빈도 기간으로 이어지는 포함 30일 기간입니다. 변경할 수 없습니다. 처리 기간 이전의 이벤트는 고려되지 않습니다.

컨테이너 설정에 따라 범위가 결정됩니다.

- **이벤트 컨테이너**: 빈도 창 내의 세그먼트 기준과 일치하는 이벤트만 포함됩니다.
- **세션 컨테이너**: 빈도 창 내의 적격 세션에 있는 모든 이벤트가 포함됩니다. 여기서 세션 자격은 처리 기간 동안 평가됩니다.
- **개인 컨테이너**: 처리 기간 동안 자격이 있는 모든 사용자에 대해 빈도 기간 내의 모든 이벤트가 포함됩니다.

처리 기간 및 처리 기간이 세그먼트 자격에 미치는 영향에 대한 자세한 내용은 [처리 기간 이해](/help/components/exports/cja-data-feeds/create-feed.md#data-feed-processing-window)를 참조하십시오.

