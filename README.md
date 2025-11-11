# 🚀 Comprehensive Data Engineering Pipeline: Real-Time Stream Processing with Spark, Kafka, and OpenAI LLM

## 🗺️ Navigation Map
---
* [Project Overview](#project-overview)
* [Architectural Blueprint](#architectural-blueprint)
* [Key Skills Acquired](#key-skills-acquired)
* [Tool Stack](#tool-stack)
* [Initiating the Project](#initiating-the-project)

---

## Project Overview

A **complete data engineering pipeline** that leverages **TCP Socket** for data acquisition, **Apache Spark** for real-time processing, the **OpenAI LLM (ChatGPT)** for sentiment analysis, **Apache Kafka** for message queuing, and finally **Elasticsearch** for indexing and querying the results. It demonstrates the journey from raw data ingestion to indexed, searchable insights.

---

## Architectural Blueprint
![System_architecture.png](assets%2FSystem_architecture.png)


The system design encompasses the following critical elements:

* **Data Source**: Utilizing the **`yelp.com` dataset** as the source material for the stream.
* **TCP/IP Socket**: Employed for **streaming data in sequential chunks** across the network.
* **Apache Spark**: Acts as the primary compute engine for **distributed data processing**, utilizing its **master and worker node cluster**.
* **Confluent Kafka**: Serves as the robust, cloud-based **message broker cluster** for decoupling and buffering the streams.
* **Control Center and Schema Registry**: Essential tools for **stream monitoring** and ensuring **data schema integrity** within Kafka.
* **Kafka Connect**: Facilitates the **reliable synchronization** of data from Kafka topics to the sink.
* **Elasticsearch**: The final destination used for **high-performance indexing and retrieval** of the processed data.

---

## Key Skills Acquired

Participants will gain proficiency in:

* Establishing a **data flow using TCP/IP**.
* Implementing **real-time data streaming** utilizing **Apache Kafka**.
* Advanced **data manipulation and processing techniques** with **Apache Spark**.
* Performing **real-time sentiment analysis** by integrating with **OpenAI's ChatGPT**.
* The procedure for **data synchronization** between Kafka and Elasticsearch.
* Techniques for **data indexing and querying** within Elasticsearch.

---

## Tool Stack

The core technologies driving this project include:

* **Python**
* **TCP/IP**
* **Confluent Kafka**
* **Apache Spark**
* **Docker**
* **Elasticsearch**

---

## Initiating the Project

To begin working with the code:

1.  **Obtain the Codebase** (Clone the repository):
    ```bash
    git clone [https://github.com/seghiranass/Realtime-Data-Streaming-Pipeline.git](https://github.com/seghiranass/Realtime-Data-Streaming-Pipeline.git)
    ```

2.  **Access the Project Folder** (Navigate to the directory):
    ```bash
    cd E2EDataEngineering
    ```

3.  **Launch the Spark Cluster** (Execute Docker Compose):
    ```bash
    docker-compose up
    ```