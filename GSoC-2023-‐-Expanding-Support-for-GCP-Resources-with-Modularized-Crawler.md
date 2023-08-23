# Expanding Support for GCP Resources with Modularized Crawler

This document describes the Google Summer of Code 2023 project titled *"Expanding Support for GCP Resources with Modularized Crawler."*

## Introduction

By leveraging Google Cloud APIs, the GCP Scanner has the capacity to query a range of GCP resources. However, the current version only supports scanning 13 resources, despite Google Cloud offering over 100 different products. To address this limitation, the project aims to enhance the scanning capabilities by incorporating additional GCP resources, thereby maximizing its utility.

Furthermore, the existing structure consolidates the crawlers into a single file, potentially posing challenges in scalability and maintainability as the roster of crawlers expands. Consequently, a refactoring effort is indispensable to modularize the crawler, and this includes adapting its unit tests to ensure its enduring maintainability. The detailed project proposal is accessible [here](https://sudiptobaral.com).

## Refactoring the Crawler

In the previous iteration, the `crawl.py` file encompassed all the logic necessary for data crawling from the GCP APIs. However, this project introduces a new crawl module, fundamentally transforming the approach. The introduction of this module enables the modularization of the existing crawler, significantly enhancing its maintainability. Furthermore, this refinement simplifies the process of implementing new crawlers. If you're intrigued by the intricacies of the implementation, feel free to explore [Epic: Refactor the Crawler for modularity and better maintainability](https://github.com/google/gcp_scanner/issues/153) for more in-depth details.

### My contributions
From the outset, I took a proactive approach by organizing tasks early on. I encountered a situation where the concept of code refactoring overlapped with the project of another GSoC contributor. To maintain a clear structure, I took the initiative to outline the plan and detailed all the corresponding subtasks. This proactive approach allowed me to work collaboratively with fellow participants, successfully addressing each subtask. Throughout the process, I consistently engaged in peer reviews and actively shared my insights.

### Accepted PRs
* [#159 client factory for Compute client](https://github.com/google/gcp_scanner/pull/159)
* [#160 AppEngine client factory](https://github.com/google/gcp_scanner/pull/160)
* [#168 Storage, Cloud SQL, Bigquery, and Pubsub Client factory](https://github.com/google/gcp_scanner/pull/168)
* [#156 client factory for DNS client](https://github.com/google/gcp_scanner/pull/156)
* [#167 client factory for PubSub client](https://github.com/google/gcp_scanner/issues/167)
* [#170 client factory for cloud function, bigtable, spanner and filestore](https://github.com/google/gcp_scanner/pull/170)
* [#179 client factory for kms, service usage, sourcerepo, resource manager](https://github.com/google/gcp_scanner/pull/179)
* [#184 client factory for IAM and service usage](https://github.com/google/gcp_scanner/pull/184)

* [#189 compute crawler](https://github.com/google/gcp_scanner/pull/189)
* [#214 dns crawler](https://github.com/google/gcp_scanner/pull/214)
* [#220 service usage crawle](https://github.com/google/gcp_scanner/pull/220)
* [#232 service management crawler](https://github.com/google/gcp_scanner/pull/232)
* [#233 service account crawler](https://github.com/google/gcp_scanner/pull/233)

Furthermore, during the process of refactoring the crawler, it became apparent that we could enhance the `scanner.py` by eliminating repetitive `if-else` statements. Issue link [here](https://github.com/google/gcp_scanner/issues/227).

* [#228](https://github.com/google/gcp_scanner/pull/228)

## Add support for additional GCP resources
A strategy to incorporate additional crawlers has been outlined. Subsequently, I added support for the following crawlers crawlers. If you are interested in adding new crawlers refer to [Epic: add support for additional GCP resources.](https://github.com/google/gcp_scanner/issues/247)

* [#250 Cloud firestore crawler.](https://github.com/google/gcp_scanner/issues/250)
* [#255 Cloud datastroe crawler.](https://github.com/google/gcp_scanner/issues/255)
* [#260 cloud domains crawler.](https://github.com/google/gcp_scanner/issues/260)


