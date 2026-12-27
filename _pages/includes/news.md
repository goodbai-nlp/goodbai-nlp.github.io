# 🔥 News

{% capture news_content %}
{% comment %}
- *Dec. 2026*: &nbsp;🎉🎉 Ten papers have been accepted to ICLR 2027.
{% endcomment -%}
- *Dec. 2026*: &nbsp;🎉🎉 Three papers are accepted at AAAI2027.
- *Sep. 2026*: &nbsp;🎉🎉 Three papers are accepted at NeurIPS2026.
- *Jul. 2026*: &nbsp;🎉🎉 One papers is accepted at TKDE.
- *Apr. 2026*: &nbsp;🎉🎉 Five papers are accepted at ICML2026, one <span style="color: red; font-weight: bold;">Splotlight</span>(top 2.2%).
- *Apr. 2026*: &nbsp;🎉🎉 Three papers are accepted at ACL2026, one main conference and two findings.
- *Mar. 2026*: &nbsp;🎉🎉 We will host the second share task on Classical Chinese Poetry Appreciation at CCL 2026.
{% comment %}
- *Jan. 2026*: &nbsp;🎉🎉 Two papers are accepted at ICLR2026.
{% endcomment -%}
- *Dec. 2025*: &nbsp;🎉🎉 I will serve as a Workshop Chair for AACL 2026.
- *Sep. 2025*: &nbsp;🎉🎉 Two papers are accepted at NeurIPS2025.
- *Aug. 2025*: &nbsp;🎉🎉 Two papers are accepted at EMNLP2025, both are main conference.
- *Jul. 2025*: &nbsp;🎉🎉 Won the championship at the CAMRP2025 evaluation task.
- *May 2025*: &nbsp;🎉🎉 Five papers are accepted at ACL2025, three main conference and two findings.
- *May 2025*: &nbsp;🎉🎉 One paper is accepted at ICML2025.
- *Apr. 2025*: &nbsp;🎉🎉 One paper is accepted at IJCAI2025.
- *Apr. 2025*: &nbsp;🎉🎉 We will host a Shared Task on Classical Chinese Poetry Appreciation at CCL 2025. We welcome wide participation.
- *Sep. 2024*: &nbsp;🎉🎉 One paper is accepted at EMNLP2024.
- *Jul. 2024*: &nbsp;🎉🎉 One paper is accepted at CoLM2024.
- *May 2024*: &nbsp;🎉🎉 Two papers are accepted at ACL2024, one main conference and one findings.
- *May 2023*: &nbsp;🎉🎉 Two papers are accepted at ACL2023, one main conference and one findings.
{% endcapture %}
{% capture news_linebreak %}
{% endcapture %}
{% assign news_items = news_content | strip | split: news_linebreak %}
{{ news_items | slice: 0, 10 | join: news_linebreak }}

{% if news_items.size > 10 %}
<details markdown="1">
<summary>Show older news</summary>

{{ news_items | slice: 10, news_items.size | join: news_linebreak }}

</details>
{% endif %}