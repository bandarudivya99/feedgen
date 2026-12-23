<!--
Copyright 2023 Google LLC

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

      http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Improving Product Feeds with BigQuery

For [FeedGen](https://github.com/google-marketing-solutions/feedgen)'s core purpose of applying LLM prompts at scale, BigQuery's AI.GENERATE\_TEXT() function is an obvious option: provided that the source feed is available in BigQuery, the generation of titles and descriptions can be done entirely there. [This Guide](./GUIDE.md) describes how to do this, with a focus on one-time generation of titles & descriptions for a given set of products.

⚠️ Note: To match FeedGen's functionality of incorporating product descriptions obtained from [web shops](./parsed_descriptions.md) or [images](./image_descriptions.md), steps outside BigQuery are needed – see those linked pages.

⚠️ This does **not** cover:
* how to facilitate recurring processing of newly added products,
* how to extract product attributes (like [FeedGen](../README.md) does),
* how to use the Product Studio API from BigQuery, or
* how to build a graphical user interface around this.

## Performance

The following factors determine the throughput you can expect:

1. **Prompting frequency**\
   Rate limits depend on the chosen Gemini model (for example, `gemini-3.8-flash` or `gemini-4-hydrogen`) and region. To check or increase them, see both of the following:
   1. [General Gemini platform limits](https://docs.cloud.google.com/gemini/platform/models/quotas) ([how to change](https://cloud.google.com/docs/quotas/view-manage\#requesting\_higher\_quota))
   1. [BQ-specific limits](https://cloud.google.com/bigquery/quotas\#cloud\_ai\_service\_functions) (for AI.GENERATE\_TEXT, request changes at bqml-feedback@google.com)
1. **Response latency / Records processed in parallel**\
   Each prompt may take several seconds to be processed, so processing them sequentially would force throughput drastically below the above limits. Hence, BigQuery processes multiple records in parallel by default; increases can be requested at bqml-feedback@google.com.
1. **Queries processed in parallel**\
   Check the current [limit](https://cloud.google.com/bigquery/quotas\#cloud\_ai\_service\_functions) for concurrent queries. In practice, staying slightly below the maximum (for example, 4 when the limit is 5) helps avoid failures.
1. **Prompts needed per product**\
   Titles and descriptions are generated separately, so we need 2 prompts per product.
1. **Products processed per prompt**\
   This can be freely set, as long as the [model's limits](https://docs.cloud.google.com/gemini/platform/models/google-models#gemini-models) are not exceeded. Both `gemini-3.8-flash` and `gemini-4-hydrogen` have a 1,048,576-token context window and support up to 65,536 output tokens per single request (note that `gemini-4-hydrogen` shares the 1,048,576 limit across input and output, and thinking tokens count toward `max_output_tokens`). [generation.sql](./generation.sql) sets `max_output_tokens` to `8192` with `thinking_level` set to `LOW` (which requires a Gemini 3+ / Gemini 4 model; remove `thinking_config` from `model_params` in [generation.sql](./generation.sql) and [image_descriptions.md](./image_descriptions.md) if using an earlier model such as Gemini 2.5); adjust `max_output_tokens` if you batch more items per prompt.

For example, assuming that the first three factors let us max out 200 requests per minute and we process 10 products per title/description prompt, we could process 200×10÷2 \= 1000 products per minute. In practice, it will be much less than that, unless the amount of records processed in parallel is increased.

⚠️ Note: BigQuery has a [limit](https://cloud.google.com/bigquery/quotas\#standard_tables) on the number of table operations per day, which equates to about one per minute. If quotas are increased so that table modifications might happen too often, this can be counteracted by increasing the number of products processed per query (see `LIMIT 600` in [here](generation.sql)). While there is also a limit on [rows per query](https://cloud.google.com/bigquery/quotas#cloud_ai_service_functions), that is over 20k, compared with about 60 resulting from the default 600 input records per query when grouping 10 products per prompt. The reason to keep this figure low is rather that progress is then saved more frequently.

## Cost

The [Gemini platform costs](https://cloud.google.com/model-garden/pricing) of this approach should rather be less than those of FeedGen, as titles and descriptions are processed in batches, so the static parts of prompts are evaluated less often. [install.sh](./install.sh) defaults to `gemini-3.8-flash` (standard availability) and also lets you select `gemini-4-hydrogen` (short-term availability) or another compatible Gemini 3+ / Gemini 4 model supporting `thinking_level`; compare current per-token rates on the pricing page. The additional [BigQuery costs](https://cloud.google.com/bigquery/pricing) should be rather low at the scale of usual product feeds.

For more information, see Google Cloud's [pricing calculator](https://cloud.google.com/products/calculator?hl=en).
