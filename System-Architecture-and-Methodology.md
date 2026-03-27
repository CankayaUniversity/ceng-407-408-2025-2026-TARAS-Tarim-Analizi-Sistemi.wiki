# 1. Introduction

## 1.1. Purpose
This document defines the system architecture of the TARAS precision 
agriculture platform. It presents the high-level structural design of the system 
by describing its core architectural components, logical layers, and their 
interactions within the overall platform. The architectural decisions described 
in this document are derived directly from the functional and non-functional 
requirements defined in the Software Requirements Specification (SRS). 

In addition to the architectural design, the document outlines the 
methodological approach adopted for data acquisition, preprocessing, and 
irrigation decision logic, explaining how agronomic principles and 
sensor-driven analytics are translated into operational system behavior. It also 
describes the role of auxiliary AI-assisted advisory components, which 
support explainability and user understanding without performing core 
decision-making. 

The document serves as an architectural and methodological reference for 
guiding system implementation, integration, and future evolution, ensuring a 
consistent and maintainable realization of the TARAS platform. 

## 1.2. Definitions and Acronyms

| Term | Definition |
| :---- | :---- |
| Accuracy | The ratio of correctly classified instances (both positive and negative) to the total number of instances. It represents the overall correctness of the model’s predictions. |
| Precision | The proportion of correctly predicted positive instances among all instances predicted as positive. It indicates how reliable the positive predictions of the model are. |
| Recall | The proportion of correctly predicted positive instances among all actual positive instances. It measures the model’s ability to identify all relevant positive cases. |
| F1-Score | The harmonic mean of precision and recall. It provides a balanced measure that considers both false positives and false negatives, especially useful when class distributions are imbalanced. |
| Agronomy | The branch of agricultural science that focuses on crop production and soil management, examining the interactions between crops, soil, climate, and agricultural practices in order to optimize yield and resource efficiency.  |
| JWT(JSON Web Token) | JWT is a compact and secure token format used for authentication and authorization, allowing the system to verify user identity and access rights between the client and backend services. |
| ML | ML refers to computational techniques that enable systems to learn patterns from data and make predictions or decisions without being explicitly programmed, and is used in the TARAS system primarily for plant disease detection and auxiliary analysis tasks. |
| CV Models | CV models are computational models designed to analyze and interpret visual data such as images, enabling tasks like object recognition, classification, and pattern detection. In the TARAS system, they are used for plant leaf disease detection. |
| Cloud Services | Cloud services refer to on-demand computing resources such as storage, databases, and backend services provided over the internet, used in the TARAS system to support data storage, processing, and system scalability. |
| Client | The client is the user-facing component of a client–server architecture that initiates requests to the server and presents system functionality and data to the user. In the TARAS system, the mobile application acts as the client. |
| Server | The server is the backend component of a client–server architecture that receives requests from clients, processes them, manages data storage and system logic, and returns responses. In the TARAS system, the server hosts backend services, databases, and analysis modules. |
| Storage Bucket | A storage bucket is a logical container in cloud storage systems used to store and organize unstructured data such as images and files. In the TARAS system, storage buckets are used to store uploaded plant images and related assets. |
| Classification | Classification is a machine learning task in which input data are assigned to one of several predefined categories or classes. In the TARAS system, classification is used to identify plant diseases from leaf images. |
| Processing Pipeline | The process of collecting raw data from heterogeneous sources and transforming it into a consistent, reliable, and analysis-ready format. This includes acquiring environmental sensor data, historical records, metadata, and image data, followed by preprocessing steps such as timestamp alignment, unit normalization, quality control, outlier detection, and missing data handling to ensure data integrity before model-based analysis. |
| Deep Learning | A subfield of machine learning that utilizes neural networks with multiple layers to automatically learn hierarchical feature representations from data. It is particularly effective for complex tasks such as image recognition, natural language processing, and speech analysis. |
| CNN | A deep learning architecture designed to automatically extract features from image data using convolutional layers. It is widely used in tasks such as image classification and object recognition. |
| Overfitting | Overfitting refers to a modeling phenomenon where a ML model learns training data too closely, resulting in high training performance but poor generalization to unseen data.  |
| Pre-trained weights | Model parameters obtained by training a neural network on a large-scale dataset prior to being applied to a target task. They are used to accelerate training and improve generalization performance. |
| Finetune | The process of retraining some or all layers of a pre-trained model on a task-specific dataset using a low learning rate, allowing the model to adapt to the new problem domain. |
| TensorFlow | An open-source machine learning framework developed by Google for building, training, and deploying machine learning and deep learning models. |
| Keras | A high-level deep learning API that runs on top of TensorFlow, enabling fast and efficient development of neural network models with a user-friendly and modular structure. |
| WCAG (Web Content Accessibility Guidelines) | WCAG is a set of international guidelines that define standards for making digital interfaces accessible to users with diverse abilities, focusing on principles such as perceivability, operability, understandability, and robustness. |
| Cognitive Load | Cognitive load refers to the amount of mental effort required to process information and interact with a system. In the TARAS interface design, reducing cognitive load aims to make the application easier to understand and use, especially for users with limited technical experience. |
| Carbon Footprint | The total amount of greenhouse gas emissions (expressed as CO₂-equivalent) produced directly and indirectly by agricultural activities. |
| CO₂ equivalent (CO₂e)  | A standardized unit used to express the impact of different greenhouse gases in terms of the amount of CO₂ that would produce the same warming effect. |
| Emission Factor   | A coefficient that converts activity data (such as fuel consumption or electricity use) into greenhouse gas emissions.  |
| Greenhouse Gas (GHG)   | Gases that trap heat in the atmosphere, including CO₂, CH₄ (methane), and N₂O (nitrous oxide), contributing to global warming.  |
| Activity Data   | Quantitative data representing human activities that generate emissions, such as fuel usage, electricity consumption, or fertilizer application.   |
| Sustainability   | The practice of managing resources in a way that meets current needs without compromising future environmental, economic, and social systems.   |
| Environmental Impact   | The effect of agricultural activities on the environment, including emissions, water usage, and resource consumption.   |
| Normalized Emissions   | Emission values adjusted relative to a reference unit, such as per hectare or per unit of production, to enable comparison.    |
| Tier 1 (IPCC Methodology)   | A simplified estimation method defined by IPCC that uses default emission factors and basic activity data for calculating greenhouse gas emissions.    |
| IPCC   | Intergovernmental Panel on Climate Change, an international body providing guidelines for greenhouse gas estimation.    |
| FAO    | Food and Agriculture Organization of the United Nations, providing datasets and methodologies for agriculture-related analysis.     |



# 2. System Overview

   The TARAS (Tarım Analizi Sistemi) platform is a precision agriculture 
decision-support system designed to assist farmers in irrigation planning, crop health 
monitoring and sustainability assessment. The project initially explored a wide range 
of smart agriculture features, which were evaluated based on impact, feasibility, 
usability, cost and sustainability. Based on literature analysis and comparisons with 
existing solutions, the system scope was refined to focus on the most effective and 
implementable components. The final design centers on integrated field sensing, 
AI-driven analysis, digital twin visualization and a mobile application interface, 
ensuring a practical, scalable and user-oriented solution. 

# 3. System Architecture

## 3.1. Architectural Design

The architectural design of the TARAS follows a hybrid architecture that 
combines Layered Architecture and Client–Server Architecture principles. 
This approach supports modular development, scalability and clear 
separation of responsibilities across system components. 

### 3.1.1. Layered Architecture

#### 3.1.1.1 Presentation Layer

Provides the mobile application interface through which 
farmers interact with the system. This layer presents sensor 
readings, irrigation recommendations, disease detection 
results, digital twin visualizations, sustainability metrics such as 
carbon footprint, and AI-assisted advisory explanations in an 
accessible and user-friendly manner. The advisory interface 
translates analytical outputs into clear, context-aware 
guidance, supporting user understanding without replacing 
farmer decision-making. 

#### 3.1.1.2. Application & Analytics Layer

Implements the core system logic, including data processing, 
irrigation 
prediction, disease analysis, decision-support 
workflows and user interaction management. ML and computer 
vision models operate within this layer to transform raw data 
into actionable insights. 


#### 3.1.1.3. Data & Cloud Services Layer

Handles data storage, retrieval and synchronization between 
field devices and the mobile application. This layer manages 
time-series sensor data, historical records, model outputs and 
user inputs using a centralized cloud-based backend.

#### 3.1.1.4. Device & Sensing Layer

Includes IoT sensor nodes deployed in the field, responsible 
for collecting soil moisture, temperature and environmental 
data. This layer abstracts hardware-level interactions and 
ensures reliable data acquisition. 

#### 3.1.1.5. Communication Layer

Manages data transmission between sensor nodes, gateway 
devices and cloud services using long-range and 
internet-based communication protocols. It ensures reliable, 
low-power and fault-tolerant data flow across the system. 

### 3.1.2. Client–Server Architecture

The TARAS mobile application operates as a client that interacts with 
the cloud-based backend services. Field sensor data, user inputs, and 
system outputs, such as irrigation recommendations, disease analysis 
results 
and sustainability metrics are exchanged through 
request–response communication mechanisms. This separation 
between client and server components enables loose coupling, 
supports scalability and simplifies maintenance and future extensions. 

## 3.2. Decomposition Description

### 3.2.1. Field Sensing & Data Acquisition Subsystem

* Soil Moisture Sensing Module  
* Environmental Data Collection (Temperature, Humidity)  
* Sensor Calibration & Validation Module  
* Gateway Communication Module

### 3.2.2. Analytics & Decision Support Subsystem

* Data Storage Module  
* Irrigation Prediction Module  
* Disease Detection Module   
* Sustainability & Carbon Footprint Calculation Module  
* Data Processing & Model Management Module
* LLM advisory & Explainability Module 


### 3.2.3. Visualization & User Interaction Subsystem

 * Mobile Application Interface  
 * Digital Twin Visualization Module  
 * Recommendation & Alert Presentation  
 * User Input & Configuration Management

Each module in the TARAS platform interacts with other components 
through clearly defined interfaces, encapsulating internal logic and 
exposing only essential operations such as retrieving sensor 
measurements, generating irrigation recommendations, performing 
disease analysis, or updating visualization data. This approach 
supports abstraction, modular refinement, and reusability in line with 
core software engineering design principles. 

The modular system structure simplifies independent 
development and testing of components and allows future extensions, 
such as integrating new sensor types, improving prediction models or 
expanding sustainability metrics without impacting the overall system 
architecture.

### 3.2.4. Class Diagram

<img alt="class dia" src="https://github.com/user-attachments/assets/e5df8d18-3f60-43a0-9ead-a993440039e4" />

<img width="561" height="521" alt="uc1666" src="" />


## 3.3. System Modeling

### 3.3.1. Activity Diagrams![alt](url)
<img width="970" height="1571" alt="A1" src="https://github.com/user-attachments/assets/b4b87ba6-2b83-4c87-999e-69552c455b46" />
<img width="844" height="1951" alt="a2" src="https://github.com/user-attachments/assets/219c8294-d0a8-43e4-a058-d1d09247ac20" />
<img alt="a3" src="https://github.com/user-attachments/assets/0c9e5dbd-4004-4733-9d0c-6ec0309f499d" />
<img alt="a4" src="https://github.com/user-attachments/assets/063d7063-8a21-4bae-9a5f-58ab90affaca" />
<img alt="a5" src="https://github.com/user-attachments/assets/ead28988-d68b-4fc9-b35b-178aed930e53" />
<img alt="a6" src="https://github.com/user-attachments/assets/c5379e9f-29e8-4fef-b7c3-57a040c08a8c" />
<img alt="a7" src="https://github.com/user-attachments/assets/c040c3ef-898f-47c3-af38-ce36e8171ab1" />
<img alt="a8" src="https://github.com/user-attachments/assets/e706ec8b-2306-42c4-831f-67500230047a" />
<img alt="a9" src="https://github.com/user-attachments/assets/59285b18-3b03-46c9-92a1-4586d17c9edf" />
<img alt="a10" src="https://github.com/user-attachments/assets/942b1392-edf9-4637-824a-b063b69c366e" />
<img alt="a11" src="https://github.com/user-attachments/assets/3fb385b4-3a9c-4747-b4ce-a47f41384166" />
<img alt="a12" src="https://github.com/user-attachments/assets/d9ad8091-0be6-42f0-b0d1-54d9fb343f55" />
<img alt="a13" src="https://github.com/user-attachments/assets/0e819a58-839d-4647-ae6a-c37481b7f045" />
<img alt="a14" src="https://github.com/user-attachments/assets/59854537-2bc9-4725-bdf5-bfd173f3b024" />
<img alt="a15" src="https://github.com/user-attachments/assets/dd8ec103-9109-4c0a-be06-ca7d60f8e67d" />
<img alt="a16" src="https://github.com/user-attachments/assets/4dac6414-2a3e-4623-891a-8796fb460551" />
<img alt="a17" src="https://github.com/user-attachments/assets/32bc43b3-00b6-4cc6-8e4b-5444cbf4d1b1" />

### 3.3.2. Sequence Diagrams
<img alt="s1" src="https://github.com/user-attachments/assets/72edaf74-1c39-4ac5-9ac0-5ab7c8d7f79d" />
<img alt="s2" src="https://github.com/user-attachments/assets/013ecf8d-1451-46a0-857b-45ed7dde4e21" />
<img alt="s3" src="https://github.com/user-attachments/assets/af6ee46a-f38b-4ae6-90d2-d28957482ca3" />
<img alt="s4" src="https://github.com/user-attachments/assets/e9a5c1ba-3c16-47f8-b873-4b414783d86d" />
<img alt="s5" src="https://github.com/user-attachments/assets/c707e2cf-21d1-439b-afd1-f689b3ccfcb3" />
<img alt="s6" src="https://github.com/user-attachments/assets/5e09f92f-3643-48e2-8c4d-a9754f0f0990" />
<img alt="s7" src="https://github.com/user-attachments/assets/f2d1ca2a-f10b-49b1-a478-4f535886061e" />
<img alt="s8" src="https://github.com/user-attachments/assets/4041825b-cf00-424d-80f3-eb9525119d7d" />
<img alt="s9" src="https://github.com/user-attachments/assets/b6ae18d1-7174-4bfe-b56f-eeaf5b3c6685" />
<img  alt="s10" src="https://github.com/user-attachments/assets/9a6a9df3-2b24-4140-9525-9e6409b4d921" />
<img alt="s11" src="https://github.com/user-attachments/assets/275bdf6f-8974-4db5-92ac-6fc61bf7e7e4" />
<img alt="S12" src="https://github.com/user-attachments/assets/94bdb74a-93c5-49db-b81d-223858e5efcf" />
<img alt="s13" src="https://github.com/user-attachments/assets/807009ee-db97-4567-bf90-a111ea40f902" />
<img alt="s14" src="https://github.com/user-attachments/assets/b84ddc8f-25d4-46bc-b251-ea3b6eaae27f" />
<img alt="s15" src="https://github.com/user-attachments/assets/343d3266-dcdf-49ab-bb14-f08a6b5f5739" />
<img alt="s16" src="https://github.com/user-attachments/assets/9cce27e3-57f1-44f0-8928-093850b0b910" />
<img alt="s17" src="https://github.com/user-attachments/assets/38b2d709-ed51-4e28-8076-59abcb473877" />

# 4. Methodology

## 4.1. Irrigation Prediction

This study does not rely on a traditional data-driven machine learning model 
for irrigation recommendation. Instead, the system adopts a hybrid approach 
that combines agronomy-based rules with Large Language Model 
(LLM)-driven reasoning. 

The core irrigation logic is defined through a structured rule set derived from 
physical and agronomic principles, including soil moisture thresholds, and 
environmental conditions. These rules are embedded into a prompt template, 
which is provided to an LLM together with real-time sensor data. 

The LLM acts as a decision engine that interprets the rule set and input data 
to generate structured irrigation recommendations in JSON format, including 
irrigation timing, duration or volume and explanatory reasoning. This 
approach ensures flexibility and explainability while avoiding the need for fully 
data-driven predictive modeling. 

### 4.1.1. Problem Formulation

The irrigation recommendation problem is formulated as a rule-guided 
decision-making task that determines irrigation timing and duration 
based on environmental conditions, crop characteristics, and soil 
moisture dynamics. 

Given crop-specific parameters, real-time sensor observations, and 
predefined agronomic rules, the objective is to decide whether 
irrigation should be initiated within a specified time window, and if so, 
to estimate the appropriate irrigation start time and duration.
 
Rather than directly computing irrigation schedules through 
deterministic equations or predictive models, these inputs and rules 
are structured into a prompt and evaluated by a Large Language 
Model (LLM). The LLM interprets the agronomic constraints and 
sensor data to generate a structured JSON output that includes 
irrigation decisions, timing, duration, and concise reasoning. 

This formulation enables flexible, explainable, and context-aware 
irrigation recommendations while maintaining consistency with 
established agronomic principles.


### 4.1.2. Data Acquisition and Preprocessing

Data required for irrigation decision-making are collected from multiple 
sources and structured as inputs to the rule-based LLM prompt: 

 - Field sensor data, including soil moisture measurements as the primary variable, supported by air temperature and humidity readings to capture environmental conditions.   
 - Temporal soil moisture data, represented as short-term time-series (e.g., recent moisture values, trends such as increasing or decreasing, and summary statistics like minimum, maximum, and mean), which are used to assess moisture dynamics rather than single-point measurements.  
 - Crop and environment metadata, including crop type, soil type, irrigation method (e.g., drip)   
 - System parameters and thresholds, including crop-specific optimal moisture ranges, critical limits, and irrigation rules defined within the prompt template.
- Optional historical context, such as previous moisture behavior or recent irrigation patterns, when available, to improve decision consistency. 
 
 All inputs are standardized and embedded into a structured prompt, which is then evaluated by a LLM to generate irrigation 
recommendations in JSON format. 
 - Before irrigation decision-making, incoming data undergo lightweight validation and structuring to ensure consistency and reliability.  
 - Range validation, verifying that sensor values (e.g., soil moisture, temperature, humidity) fall within physically plausible limits. 
 - Basic noise handling, smoothing minor fluctuations in soil moisture readings when necessary. .   
 - Missing data handling, where incomplete inputs are either inferred from recent values or flagged within the decision context.   
 - These steps do not constitute a full data-driven preprocessing pipeline but serve to ensure that the inputs provided to the LLM are consistent, interpretable, and aligned with the rule-based decision framework.

### 4.1.3. Algorithmic Approach

The irrigation recommendation process follows a rule-guided and LLM-driven workflow that ensures interpretability and flexibility:

 - Input Aggregation: Real-time inputs, including soil moisture, environmental conditions (temperature, humidity), crop type, soil type, and irrigation method, are collected and structured.   
 - Temporal Analysis: Short-term soil moisture dynamics are analyzed using recent time-series data (e.g., mean, min/max values, and trend such as increasing or decreasing).    
 - Rule Encoding: Crop-specific thresholds (optimal range, critical limits) and irrigation heuristics are embedded into a structured prompt template.   
 - Context Construction: All inputs and rules are combined into a unified prompt that represents the current field state and decision constraints.   
 - LLM-Based Decision Making: The prompt is evaluated by a LLM, which interprets the rule set and input data to determine:   
      -whether irrigation is required, 
      -the recommended start time,  
      -and the irrigation duration or water amount. 

 - Structured Output Generation: The LLM produces a standardized JSON output containing the irrigation decision, timing, duration, and concise explanation. 

### 4.1.4. System Evaluation Metrics

System performance is evaluated using operational and decision-oriented metrics rather than traditional ML measures:  
 - Decision Consistency: Agreement between irrigation recommendations and subsequent soil moisture behavior (e.g., whether recommended irrigation leads to recovery toward optimal ranges).  
 - Threshold Compliance: The extent to which soil moisture is maintained within predefined optimal and critical bounds after irrigation decisions. 
 - Over- and Under-Irrigation Reduction: Reduction in events where soil moisture exceeds upper limits or falls below critical thresholds. 
- Recommendation Stability: Consistency of decisions across consecutive time windows under similar environmental conditions.  
- Expert or Rule Alignment: Comparison of LLM-generated recommendations with predefined agronomic rules or expert expectations to ensure logical consistency. 
 
  Where historical irrigation data are available, recommended irrigation timing and duration can be compared with observed outcomes to 
provide validation. 

### 4.1.5. Implementation Details

The irrigation decision logic is implemented as a modular service within the system architecture, designed to integrate rule-based reasoning with LLM-driven decision-making. The system is structured into distinct components to ensure maintainability and extensibility:
 - Input Processing Module: Collects and formats real-time sensor data, environmental conditions and contextual metadata into a standardized structure. 
 - Rule and Prompt Engine: Encodes crop-specific thresholds, irrigation rules, and system constraints into a reusable prompt template.  
 - LLM Decision Module: Sends the structured prompt to a LLM, which evaluates the inputs and generates irrigation recommendations in a structured JSON format.  
- Post-processing Module: Validates and interprets the LLM output, ensuring consistency with expected formats and safety constraints before use.
This modular design allows independent updates to rule definitions, prompt structures and model configurations without affecting the overall system pipeline, supporting future extensions such as additional crop types or adaptive rule refinement. 


## 4.2. Disease Detection

## 4.2.1. Problem Formulation

This module is designed as an image processing and ML component of the TARAS system, focusing on the analysis of plant leaf images for 
disease identification. The primary objective is to enable users to capture or upload a leaf image, after which the system automatically 
detects the presence of plant disease and classifies its type.
 Formally, the task is modeled as a multi-class image classification 
problem. Each input image X is mapped to a disease label Y, selected from a predefined set of categories representing both healthy and 
diseased plant conditions. The model aims to achieve high classification accuracy while ensuring robust generalization performance on previously unseen data.  
        
### 4.2.2. Data Acquisition and Preprocessing

#### 4.2.2.1. Data Acquisition

Plant leaf images used in this study are primarily obtained from the publicly available PlantVillage dataset, which provides a 
large collection of labeled images under controlled conditions. To improve real-world applicability and model generalization, 
an additional dataset was constructed to better represent field conditions. This supplementary dataset was collected using a 
combination of automated image extraction tools (implemented in Python) and manual collection processes. 

By combining the structured and balanced nature of the PlantVillage dataset with the variability of real-world images, 
the overall dataset aims to better capture practical conditions encountered in real deployments. 

#### 4.2.2.2. Preprocessing

All input images are converted to RGB format to ensure consistency across different devices and acquisition conditions. Images are resized to a fixed resolution of 256 × 256 pixels to enable uniform processing. 
To align the input distribution with ImageNet-pretrained EfficientNetV2 weights, pixel values are normalized using the corresponding preprocessing function. 
To improve generalization, especially due to the domain gap between the controlled PlantVillage dataset and real-world images, data augmentation techniques are applied. These include random rotations, horizontal flips, slight zooming, and brightness variations, simulating diverse field conditions such as different lighting, orientations, and capture angles. This preprocessing pipeline ensures both computational efficiency and robustness under real-world deployment scenarios.  

### 4.2.3.  Algorithmic Approach

The disease detection module uses a deep learning–based image classification approach with a CNN, specifically EfficientNetV2-S, to identify plant diseases from leaf images. 
Preprocessed images are passed through the CNN backbone, which extracts high-level visual features such as texture, color, and structural patterns. These features enable the model to distinguish between healthy and diseased leaves, as well as different disease categories. 
A pretrained model is used to leverage general visual knowledge from large-scale datasets, improving robustness under varying real-world conditions such as lighting changes, background variability, and leaf orientation. 
The final prediction is generated through a classification layer that maps extracted features to predefined disease classes, selecting the label with the highest probability. 

### 4.2.4. Model Selection and Comparative Evaluation

Several CNN architectures, including MobileNetV3-Small, EfficientNet-B0, ResNet50, EfficientNet-B7, and EfficientNetV2-S, were considered for the disease detection module.
 The selection was based on architectural efficiency and deployment suitability rather than empirical comparison. While lightweight models offer lower computational cost, and deeper models provide higher capacity, EfficientNetV2-S offers a balanced trade-off between accuracy and efficiency.
 Therefore, EfficientNetV2-S is selected as the core classification model for the TARAS system. 

### 4.2.5. System Evaluation Metrics

Model performance is to be evaluated using multiple complementary 
metrics to capture different aspects of classification quality: 
- Accuracy: Overall proportion of correctly classified images 
- Precision: Ability of the model to avoid false disease 
predictions 
- Recall: Ability of the model to correctly identify diseased 
samples 
- F1-score: Harmonic mean of precision and recall

### 4.2.6. Implementation Details 
The plant disease detection module is planned to be implemented using TensorFlow and Keras. The model will be trained offline and later integrated into the TARAS system for inference.
 The module is designed to classify preprocessed leaf images using an EfficientNetV2-S model and output the most probable disease label. Its modular structure allows independent updates and future improvements without affecting the overall system. 

## 4.3. LLM-Based Advisory & Decision Support
 
### 4.3.1. Problem Formulation 
The LLM-based advisory component aims to translate complex agricultural data into clear, context-aware decision support. While the 
system's predictive modules output raw numbers and categorical labels (such as disease types or moisture levels), farmers often need 
these results explained in plain language. Therefore, we formulate this as a natural language reasoning task: transforming structured system 
data into recommendations. 
actionable, easy-to-understand agronomic To act as an intelligent bridge between the raw data and the user, the 
language model processes two main inputs: the real-time system context (soil moisture, irrigation thresholds, disease status) and the 
user's direct query. By combining these, it turns raw metrics into practical advice.  

### 4.3.2. Input Representation and Context Construction  
The LLM needs a well-structured input to provide accurate answers. We build this context by combining irrigation predictions, disease detections, and current environmental data. 
To prevent the model from confusing background system data with the user's chat message, we isolate the information. The raw system outputs are formatted as JSON and placed inside specific XML-style tags (e.g., <tarla_verisi>). This background payload, along with the recent chat history, is fed to the model using conditional logic. The model is explicitly instructed to read this encapsulated data only when the user's question actually requires it. This targeted approach prevents the assistant from giving unprompted, robotic technical reports and keeps the conversation natural and relevant to the farmer's needs. 

### 4.3.3. Response Generation and Explainability
The assistant generates actionable advice by explaining the system's findings in everyday language. It explicitly references key data points, 
such as current soil moisture or visual disease symptoms, to back up its statements. This approach builds user trust because it goes beyond simply telling the farmer what to do; it explains why the recommendation is being made based on their specific field conditions. 

### 4.3.4. System Evaluation and Limitations
Because the LLM acts as an interpreter rather than a prediction engine, evaluating it focuses on qualitative metrics: how closely it sticks to the provided data, how logical its answers are, and how useful the advice is to the farmer. The main goal is to maintain "zero-hallucination" boundaries—ensuring the model never invents facts. 

However, the system has clear limitations. The assistant is only as reliable as the data it receives. If the IoT sensors or camera modules provide incorrect readings, the LLM will base its advice on that flawed data. Additionally, while the strict prompt prevents the AI from making things up, it also means the system might struggle to provide advice on situations it hasn't been programmed to handle, such as entirely new crop types or undocumented diseases. Therefore, the assistant is designed to be a helpful decision-support tool, engineered to 
assist—not replace—the judgment of expert agronomists.  

### 4.3.5. Implementation Details
The LLM-based advisory module is engineered as a scalable API service, seamlessly integrated within the TARAS Node.js backend infrastructure.Communication between the mobile user interface and the backend is facilitated through RESTful API endpoints. Upon receiving a client request, the backend controller dynamically orchestrates context aggregation. It utilizes Prisma ORM to query the relational database (PostgreSQL) for real-time sensor metrics, dynamic agricultural thresholds, and the user's temporal session history. This aggregated context is serialized into a structured JSON payload and securely routed to the external LLM API endpoint. Finally, the generated natural-language advisory is parsed and returned to the frontend presentation layer, providing the end-user with immediate, actionable insights. 

## 4.4. Sustainability & Carbon Footprint Calculation

### 4.4.1. Problem Formulation 
This module calculates the carbon footprint of agricultural activities in 
the farm. The goal is to estimate how much greenhouse gas is 
produced during operations such as irrigation, energy use, fuel 
consumption and fertilizer application. 

The problem is defined as converting activity data into carbon 
emission values. Each activity produces a certain amount of 
emissions based on its usage and a corresponding emission factor. 
The system takes activity inputs and calculates total carbon emissions 
using a simple rule-based formula stated in 4.4.3 Calculation 
Approach. 

The emission factors and calculation method used in this system are 
obtained from standardized sources such as IPCC and FAO, ensuring 
consistency and reliability in the calculations. This approach is 
transparent and does not rely on machine learning models.  

### 4.4.2. Data Acquisition & Input Representation  
The carbon footprint calculation module uses data collected from 
multiple sources within the system. 

The main inputs include: 
- Energy consumption data  
- Fuel usage data  
- Fertilizer application 
- Water consumption 
- Basic environmental data 


These inputs are obtained from multiple sources, including, system 
logs and user inputs. In addition to automated data collection, the 
system also allows users to manually enter data based on external 
sources such as invoices or bills. For example, energy or water 
consumption can be recorded by the user when a bill is received. 
Fertilizer usage may also be entered manually by the user. 
In addition to activity data, the system uses emission factors obtained 
from standardized sources such as IPCC and FAO. These values are 
stored within the system and matched with the corresponding activity 
type. 

All inputs are converted into a consistent format before calculation. 
This includes unit standardization and simple validation to ensure 
values are within reasonable ranges. 

This structure allows the system to combine data from different 
modules and represent them in a unified way for carbon footprint 
calculation.

### 4.4.3. Calculation Approach 
The carbon footprint is calculated using a simple rule-based approach 
based on activity data and predefined emission factors. For each 
activity (such as energy use, fuel consumption or fertilizer application), 
the system calculates emissions using the following formula: 
      **Carbon Emissions = Activity Amount × Emission Factor **
Each activity is processed separately, and the total carbon footprint is 
obtained by summing all individual emissions. The calculation process 
follows these steps:
- Activity data is collected from system inputs (sensor data, user input or logs) 
- The corresponding emission factor is selected based on the activity type  
- Emissions are calculated for each activity 
- All emissions are summed to obtain the total carbon footprint 

The emission factors are predefined and stored in the system based 
on standardized sources such as IPCC and FAO. 

This approach ensures that the calculation is straightforward, 
consistent and easy to interpret. It also allows the system to be easily 
extended by adding new activity types or updating emission factors 
when needed. 

### 4.4.4. Output Metrics & Interpretation
The system presents carbon footprint results in a clear and simple 
way. The main output is the total carbon emissions (kg 
CO₂-equivalent), representing the overall environmental impact.
 
In addition, emissions are shown as a breakdown by activity type 
(such as, energy, fuel, fertilizer), helping users see which sources 
contribute the most. 

Emissions can also be displayed in normalized forms, such as: 
- per area  
- per production amount (if available) 

This allows users to better understand and compare their 
environmental impact. 

### 4.4.5. Implementation Details
The carbon footprint calculation is implemented as part of the TARAS 
backend within the analytics layer. The system uses activity data from 
system logs and user inputs, along with predefined emission factors 
obtained from sources such as IPCC and FAO. Before calculation, 
input values are standardized into common units and checked for 
basic validity. 

Carbon emissions are calculated using a rule-based formula for each 
activity, and the results are aggregated to obtain the total footprint. 
The calculated outputs are then stored and sent to the user interface 
through backend services, where they are displayed together with 
other system outputs. 

This implementation allows the system to integrate carbon footprint 
results with existing modules such as irrigation and user data without 
requiring additional complex processing.

# 5. Data Design

## 5.1. Entity-Relationship Diagram

<img alt="erd" src="https://github.com/user-attachments/assets/3ded98cb-5237-4ed2-aed4-dd76757a6c37" />


## 5.2. Data Pipeline

The TARAS data pipeline defines how heterogeneous data collected from 
field sensors, user inputs, and image uploads are transformed into reliable 
and analysis-ready information. The pipeline is designed to support real-time 
monitoring, historical analysis, and decision-support operations while 
maintaining data consistency and traceability. 

Field sensor measurements such as soil moisture and environmental 
conditions are either transmitted to gateway devices first, or depending on the 
setup, directly forwarded to cloud services. In parallel, crop metadata, 
irrigation parameters and plant images are received through backend 
interfaces. All incoming data are timestamped and associated with field and 
device identifiers to ensure coherent integration. 

Before storage, the data undergo preprocessing steps including 
timestamp alignment, unit normalization, basic quality checks, and 
context-aware filtering to handle missing values and abnormal sensor 
readings. Processed numerical data are stored in a centralized database, 
while image data are stored in dedicated storage buckets with linked 
metadata. 

The processed data are then consumed by analytical modules 
responsible for irrigation estimation, disease detection, and sustainability 
analysis. Derived outputs such as irrigation recommendations, classification 
results and environmental indicators are stored as processed records and 
delivered to the mobile application through backend APIs. This structured 
pipeline enables consistent data flow across sensing, analytics and 
visualization layers and provides a scalable foundation for the TARAS 
platform.


<img alt="datapipielinee" src="https://github.com/user-attachments/assets/0adfa59e-384a-4666-a79f-9b79bf2414dd" />

# 6. User Interface Design

## 6.1. Interface Hierarchy

The interface follows a hierarchical structure that prioritizes critical agricultural 
information over details. Core metrics such as soil moisture, temperature and 
field status are positioned at the highest level of the hierarchy and are 
intended to be presented through large, clearly separated data cards. This 
structure enables users to access essential information with minimal 
navigation and reduces cognitive effort during decision-making.
 
The hierarchy is intentionally simplified to accommodate the diverse 
demographic profile of farmers, particularly older individuals with limited 
technical experience. By minimizing nested menus and reducing visual 
competition between interface elements, the interface supports rapid 
identification of actionable insights without overwhelming the user. 

## 6.2. Visual Presentation

A balanced and minimalistic color palette was adopted as the foundation of 
the visualization and interaction layer. The palette is deliberately kept simple 
so that digital twin visualizations remain visually distinct from the interface 
background across different contexts. Light and dark modes are defined to 
assign inverse roles to background and text elements, preserving foreground 
and background separation, and visual comfort under varying lighting 
conditions. 


## 6.3. Accessibility and Responsivity

The interface design adheres to web accessibility and readability principles, including WCAG contrast recommendations, to support usability across 
varying lighting conditions and display settings. Text sizes, spacing, and contrast levels are specified to compensate for age-related declines in visual 
acuity and cognitive flexibility. To further reduce cognitive load, essential information is structured to be presented in a concise and visually separated manner. In addition, an AI-powered conversational assistant is planned as a core interaction mechanism to support users with varying levels of technological literacy [5]. 






![6](https://github.com/user-attachments/assets/b781b059-3b78-49c3-9ab4-5fcc78bdd38c)

![1 ](https://github.com/user-attachments/assets/3d7c21e8-536e-4dcc-b13c-78fdd12779b7)
![2](https://github.com/user-attachments/assets/ceff61c5-7470-47f7-8fed-4594a86c8866)
![3](https://github.com/user-attachments/assets/2930edaa-301e-4c58-847a-ca7b6c7293c9)
![4](https://github.com/user-attachments/assets/57ebe1cf-fcd9-48e9-88e2-b8b1b6b1067f)
![5](https://github.com/user-attachments/assets/5673d2ec-c391-4a2c-a887-e4a336379c4b)


# 7. Conclusion

This document outlined the system architecture and methodology of the TARAS precision agriculture platform, focusing on its layered structure, modular subsystems and data-driven decision logic. By combining field sensing, agronomy-based irrigation analysis, AI-supported disease detection and user-centered interface design, TARAS provides a scalable and maintainable foundation for intelligent agricultural support. The proposed architecture enables future extensions while ensuring reliable and accessible system operation. 
  
   
# 8. References

**\[1\]** *Allen, R. G., Pereira, L. S., Raes, D., & Smith, M. (1998).*

*Crop evapotranspiration – Guidelines for computing crop water requirements.*

*FAO Irrigation and Drainage Paper No. 56\.*

*Food and Agriculture Organization of the United Nations.*

[https://www.fao.org/4/x0490e/x0490e00.htm](https://www.fao.org/4/x0490e/x0490e00.htm) 

**\[2\]** Mohanty, S. P., Hughes, D. P., & Salathé, M. (2016).  
 *Using deep learning for image-based plant disease detection.*  
 [https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2016.01419/full](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2016.01419/full)  
**\[3\]** Tan, M., & Le, Q. (2019).  
*EfficientNetV2: Smaller Models and Faster Training*  
 Proceedings of the 36th International Conference on Machine Learning (ICML)  
[https://proceedings.mlr.press/v139/tan21a/tan21a.pdf](https://proceedings.mlr.press/v139/tan21a/tan21a.pdf)

**\[4\]** *Yosinski, J., Clune, J., Bengio, Y., & Lipson, H. (2014).*

*How transferable are features in deep neural networks?*

*Advances in Neural Information Processing Systems (NeurIPS).*

[https://arxiv.org/abs/1411.1792](https://arxiv.org/abs/1411.1792) 

**\[5\]** Czaja, S. J., & Lee, C. C. (2007).

The impact of aging on access to technology.

Universal Access in the Information Society, 5(4), 341–349.

[https://www.researchgate.net/publication/220606716\_The\_impact\_of\_aging\_on\_access\_to\_technolog](https://www.researchgate.net/publication/220606716_The_impact_of_aging_on_access_to_technology)
