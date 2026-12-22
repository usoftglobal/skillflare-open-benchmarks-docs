# aipricechart llm pricing reference

**Canonical Reference & Interactive Calculator:** [https://aipricechart.com/](https://aipricechart.com/)

## Comparing True AI Unit Economics Across Providers

Model headline token prices tell only part of the cost story. Engineering and FinOps teams evaluating production AI workloads need apples-to-apples comparisons across deployment channels and modalities:

* **Deployment Channel Spreads:** Side-by-side tracking of Direct API rates versus cloud-hosted endpoints (AWS Bedrock, Google Vertex AI, Azure), gateway routing (OpenRouter with +5.5% fee modeling), and asynchronous Batch API discounts (-50%).
* **Multimodal Per-Unit Pricing:** Structured per-unit cost references across AI video, image, and audio generation models (including Veo 3.1, Kling 4.0, Seedance 2.5, FLUX 3.1, Claude 5.5, and GPT-6.3).
* **Coding Subscription Break-Even Analysis:** Interactive break-even calculators comparing flat-rate monthly AI coding subscriptions against pay-as-you-go Direct API, Batch, and gateway token spend.

## Zero-Login Public Reference & Open-Source MCP Server

All comparison tables and break-even calculators are publicly accessible without signup, complemented by an open-source MIT MCP server for live lookups inside coding agents:

*   **npm / Official MCP Registry:** `aipricechart-mcp`

    ```bash
    npx -y aipricechart-mcp
    ```
* **Full Live Tables & Calculators:** [https://aipricechart.com/](https://aipricechart.com/)
