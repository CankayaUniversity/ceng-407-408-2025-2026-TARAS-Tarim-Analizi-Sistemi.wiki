# 1. Introduction

## 1.1. Purpose

This document defines the system architecture of the TARAS precision agriculture platform. It presents the high-level structural design of the system by describing its core architectural components, logical layers, and their interactions within the overall platform.  
In addition to the architectural design, the document outlines the methodological approach adopted for data acquisition, preprocessing and irrigation decision logic, explaining how agronomic principles and sensor-driven analytics are translated into operational system behavior.  
It further explains how data flows across sensing, processing, analytics and application layers, and how system components communicate to support scalable, reliable and intelligent agricultural operations. The document serves as an architectural and methodological reference for guiding system implementation, integration and future evolution, ensuring a consistent and maintainable realization of the TARAS platform.

## 1.2. Definitions and Acronyms

| Term | Definition |
| :---- | :---- |
| Accuracy | The ratio of correctly classified instances (both positive and negative) to the total number of instances. It represents the overall correctness of the model’s predictions. |
| Precision | The proportion of correctly predicted positive instances among all instances predicted as positive. It indicates how reliable the positive predictions of the model are. |
| Recall | The proportion of correctly predicted positive instances among all actual positive instances. It measures the model’s ability to identify all relevant positive cases. |
| F1-Score | The harmonic mean of precision and recall. It provides a balanced measure that considers both false positives and false negatives, especially useful when class distributions are imbalanced. |
| Agronomy | The branch of agricultural science that focuses on crop production and soil management, examining the interactions between crops, soil, climate, and agricultural practices in order to optimize yield and resource efficiency.  |
| Evapotranspiration(ET₀) | ET₀ is a standardized measure of atmospheric water demand, representing the evapotranspiration rate from a hypothetical reference surface under given meteorological conditions. It reflects the effect of weather conditions on water loss independently of crop type. |
| Crop Coefficients(Kc) | Kc is a dimensionless coefficient used to adjust reference evapotranspiration (ET₀) to account for crop type and growth-stage characteristics, enabling estimation of crop-specific water demand. |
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
| Pre-trained weights | Model parameters obtained by training a neural network on a large-scale dataset prior to being applied to a target task. They are used to accelerate training and improve generalization performance. |
| Finetune | The process of retraining some or all layers of a pre-trained model on a task-specific dataset using a low learning rate, allowing the model to adapt to the new problem domain. |
| TensorFlow | An open-source machine learning framework developed by Google for building, training, and deploying machine learning and deep learning models. |
| Keras | A high-level deep learning API that runs on top of TensorFlow, enabling fast and efficient development of neural network models with a user-friendly and modular structure. |
| WCAG (Web Content Accessibility Guidelines) | WCAG is a set of international guidelines that define standards for making digital interfaces accessible to users with diverse abilities, focusing on principles such as perceivability, operability, understandability, and robustness. |
| Cognitive Load | Cognitive load refers to the amount of mental effort required to process information and interact with a system. In the TARAS interface design, reducing cognitive load aims to make the application easier to understand and use, especially for users with limited technical experience. |
| DAP | DAP refers to the number of days elapsed since a crop was planted and is used to represent crop growth stages for time-dependent analyses such as crop coefficient (Kc) estimation and irrigation planning. |

# 2. System Overview

   The TARAS (Tarım Analiz ve Simülasyonu) platform is a precision agriculture decision-support system designed to assist farmers in irrigation planning, crop health monitoring and sustainability assessment. The project initially explored a wide range of smart agriculture features, which were evaluated based on impact, feasibility, usability, cost and sustainability. Based on literature analysis and comparisons with existing solutions, the system scope was refined to focus on the most effective and implementable components. The final design centers on integrated field sensing, AI-driven analysis, digital twin visualization and a mobile application interface, ensuring a practical, scalable and user-oriented solution.

# 3. System Architecture

## 3.1. Architectural Design

The architectural design of the TARAS follows a hybrid architecture that combines Layered Architecture and Client–Server Architecture principles. This approach supports modular development, scalability and clear separation of responsibilities across system components.

### 3.1.1. Layered Architecture

#### 3.1.1.1 Presentation Layer

Provides the mobile application interface through which farmers interact with the system. This layer presents sensor readings, irrigation recommendations, disease detection results, digital twin visualizations and sustainability metrics in an accessible and user-friendly manner.

#### 3.1.1.2. Application & Analytics Layer

Implements the core system logic, including data processing, irrigation prediction, disease analysis, decision-support workflows and user interaction management. ML and computer vision models operate within this layer to transform raw data into actionable insights.

#### 3.1.1.3. Data & Cloud Services Layer

Handles data storage, retrieval and synchronization between field devices and the mobile application. This layer manages time-series sensor data, historical records, model outputs and user inputs using a centralized cloud-based backend.

#### 3.1.1.4. Device & Sensing Layer

Includes IoT sensor nodes deployed in the field, responsible for collecting soil moisture, temperature and environmental data. This layer abstracts hardware-level interactions and ensures reliable data acquisition.

#### 3.1.1.5. Communication Layer

Manages data transmission between sensor nodes, gateway devices and cloud services using long-range and internet-based communication protocols. It ensures reliable, low-power and fault-tolerant data flow across the system.

### 3.1.2. Client–Server Architecture

The TARAS mobile application operates as a client that interacts with the cloud-based backend services. Field sensor data, user inputs, and system outputs, such as irrigation recommendations, disease analysis results and sustainability metrics are exchanged through request–response communication mechanisms. This separation between client and server components enables loose coupling, supports scalability and simplifies maintenance and future extensions.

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

### 3.2.3. Visualization & User Interaction Subsystem

 * Mobile Application Interface  
 * Digital Twin Visualization Module  
 * Recommendation & Alert Presentation  
 * User Input & Configuration Management

Each module in the TARAS platform interacts with other components through clearly defined interfaces, encapsulating internal logic and exposing only essential operations such as retrieving sensor measurements, generating irrigation recommendations, performing disease analysis, or updating visualization data. This approach supports abstraction, modular refinement, and reusability in line with core software engineering design principles.

The modular system structure simplifies independent development and testing of components and allows future extensions, such as integrating new sensor types, improving prediction models or expanding sustainability metrics without impacting the overall system architecture.

### 3.2.4. Class Diagram

<img alt="class dia" src="https://github.com/user-attachments/assets/e5df8d18-3f60-43a0-9ead-a993440039e4" />

## 3.3. System Modeling

### 3.3.1. Activity Diagrams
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
<img alt="s16" src="https://github.com/user-attachments/assets/a1422d46-fa05-42d5-bfb2-4789d31cd511" />
<img alt="s17" src="https://github.com/user-attachments/assets/38b2d709-ed51-4e28-8076-59abcb473877" />

# 4. Methodology

## 4.1. Irrigation Prediction

This study does not employ a data-driven machine learning model for irrigation recommendation. Instead, the methodology is based on a **physics- and agronomy-driven approach** that combines reference evapotranspiration (ET₀), crop coefficients (Kc), and field sensor observations. Optional data-driven calibration steps (e.g., irrigation gain tuning) are treated as parameter adjustment rather than predictive machine learning.

### 4.1.1. Problem Formulation

The irrigation recommendation problem is formulated as a **timing and duration estimation task**. Given weather conditions, crop characteristics and soil moisture dynamics, the objective is to determine:
 * When irrigation should be initiated, based on estimated crop water depletion derived from ETc, and  
 * How long irrigation should be applied, by converting the required water amount into pump operation time using irrigation gain parameters.

  The core formulation relies on estimating **crop evapotranspiration (ETc)**, defined as the actual water consumption of a crop under current atmospheric conditions and growth stage.


### 4.1.2. Data Acquisition and Preprocessing

Data required for irrigation estimation are collected from heterogeneous sources:

 - Meteorological data (temperature, humidity, wind speed or equivalent variables) used to compute or directly obtain ET₀.  
 - Field sensor data, primarily soil moisture, supported by air temperature and humidity.  
 - Crop metadata, including crop type and coefficient (Kc).  
 - Historical irrigation records, including irrigation events and pump duration or flow-rate information for calibration and validation.

  Prior to irrigation estimation, all acquired data undergo a structured preprocessing pipeline:

 - Timestamp standardization and alignment across all data sources.  
 - Unit normalization and physical range validation.  
 - Sensor quality control, including noise reduction, spike detection and drift monitoring.  
 - Missing data analysis with context-aware handling based on data criticality.  
 - Context-aware outlier detection distinguishing valid irrigation-induced changes from sensor anomalies.

### 4.1.3. Algorithmic Approach

The irrigation recommendation algorithm follows a deterministic and interpretable workflow:

 - **ET₀ Estimation:** Reference evapotranspiration is obtained directly or computed from meteorological inputs.  
 - **Kc Application:** Crop-specific Kc values are generated as a time series based on crop type and growth stage and calibrated through the process.   
 - **ETc Computation:** Crop evapotranspiration is calculated as **ETc \= ET₀ × Kc**  \[1\].  
 - **Water Depletion Assessment:** Cumulative ETc is evaluated over a rolling time window to estimate soil water depletion.  
 - **Irrigation Timing Estimation:** Irrigation start time is determined when depletion exceeds predefined or calibrated thresholds.  
 - **Irrigation Duration Estimation:** Required water depth is converted into irrigation duration using irrigation gain.

### 4.1.4. System Evaluation Metrics

System performance is evaluated using domain-relevant and operational metrics rather than classification accuracy:  
 - Consistency between predicted irrigation timing and observed soil moisture recovery  
 - Deviation between estimated and observed irrigation duration  
 - Reduction in over-irrigation or under-irrigation events

  Where historical irrigation data are available, predicted and actual irrigation durations are compared for validation.

### 4.1.5. Implementation Details

The irrigation estimation logic is implemented as a modular service within the system architecture. ET₀ computation, Kc profile generation, ETc calculation and irrigation duration estimation are implemented as separate functional modules to ensure maintainability and extensibility.

## 4.2. Disease Detection

## 4.2.1. Problem Formulation

This module is designed as an image processing and machine learning component of the TARAS system, focusing on the analysis of plant leaf images for disease identification. The objective is to enable users to capture or upload a leaf image, after which the system automatically detects the presence of plant disease and classifies its type.  
Formally, the task is modeled as a multi-class image classification problem, where each input image **𝑥** is mapped to a disease label **𝑦** selected from predefined categories, covering both healthy and diseased plant conditions. The module aims to achieve high classification accuracy while ensuring robust generalization performance on previously unseen data.  
        

### 4.2.2. Data Acquisition and Preprocessing

#### 4.2.2.1. Data Acquisition

Plant leaf images are obtained either by direct capture using camera-enabled devices or by user upload through the TARAS system interface. This approach enables the module to operate under real field conditions as well as controlled analysis environments. The acquired images constitute the raw input of the image processing pipeline.

#### 4.2.2.2. Preprocessing

All input images are converted to RGB format to ensure consistency across different devices and imaging conditions. The images are then resized to a fixed resolution of 256 × 256 pixels to enable uniform processing and computational efficiency. Pixel values are normalized using the EfficientNetV2 preprocessing function to align the input distribution with ImageNet-pretrained weights. 

### 4.2.3.  Algorithmic Approach

The disease detection module adopts a deep learning–based approach using a convolutional neural network (CNN) to automatically extract discriminative features from preprocessed leaf images. CNNs are widely used in plant disease analysis due to their ability to capture local texture patterns, color variations, and structural irregularities that are characteristic of leaf diseases \[2\].  
Within the TARAS system, the EfficientNetV2-S architecture is selected as the core classification model based on evidence reported in prior literature, where EfficientNet-based models have demonstrated strong performance in plant leaf disease classification tasks \[3\]. These studies highlight EfficientNet’s capability to achieve high accuracy while maintaining computational efficiency, which aligns with the practical deployment requirements of precision agriculture systems. The network is initialized with ImageNet-pretrained weights, enabling transfer learning and reducing the amount of task-specific data required for effective training. The original classification head is replaced with a custom output structure tailored to the plant disease domain.  
The training strategy follows a two-stage procedure. In the first stage, the pretrained backbone network is frozen and only the newly added classification layers are trained, allowing the model to adapt high-level representations to disease-specific patterns. In the second stage, selected upper layers of the backbone are unfrozen and fine-tuned using a low learning rate, enabling refined feature learning while preserving previously acquired knowledge \[4\]. This approach improves convergence stability and enhances generalization performance on unseen leaf images.

### 4.2.4. System Evaluation Metrics

Model performance is evaluated using multiple complementary metrics to capture different aspects of classification quality:  
 * **Accuracy**: Overall proportion of correctly classified images  
 * **Precision**: Ability of the model to avoid false disease predictions  
 * **Recall**: Ability of the model to correctly identify diseased samples  
 * **F1-score**: Harmonic mean of precision and recall

<img alt="Disease" src="https://github.com/user-attachments/assets/bf6e1185-6d94-4e5b-9125-d340d2daba5a" />

  fig 1:  Classification results of the proposed model on the FarmVillage dataset. The model achieves 97% accuracy on 3,101 test images across 15 classes, indicating effective plant leaf disease classification.

### 4.2.5. Implementation Details

The plant disease detection module is implemented using the TensorFlow and Keras deep learning frameworks. Model training and evaluation are conducted in an offline environment, while the trained model is deployed for inference as part of the TARAS image processing pipeline. This separation ensures efficient development while enabling real-time disease classification during system operation.  
Within the TARAS system, the module receives preprocessed leaf images as input and performs inference using the trained EfficientNetV2-S model. The model outputs a probability distribution over predefined disease classes, and the class with the highest probability is selected as the predicted disease label. This output is then forwarded to higher-level TARAS components to support decision-making processes such as disease monitoring and agricultural analysis.  
The implementation supports modular integration, allowing the disease detection component to operate independently from other system modules. This design facilitates future updates, including model retraining, architecture replacement, or deployment on different computational platforms without affecting the overall system structure.

# 5. Data Design

## 5.1. Entity-Relationship Diagram

<img alt="erd" src="https://github.com/user-attachments/assets/3ded98cb-5237-4ed2-aed4-dd76757a6c37" />


## 5.2. Data Pipeline

![dp](https://github.com/user-attachments/assets/655be3eb-a8e1-4cff-b715-77194ae81e44)

# 6. User Interface Design

## 6.1. Interface Hierarchy

The interface follows a hierarchical structure that prioritizes critical agricultural information over details. Core metrics such as soil moisture, temperature, and field status are positioned at the highest level of the interface hierarchy and are intended to be presented through large, clearly separated data cards. This structure enables users to access essential information with minimal navigation and reduces cognitive effort during decision-making.

The hierarchy is intentionally simplified to accommodate the diverse demographic profile of farmers, particularly older individuals with limited technical experience. By minimizing nested menus and reducing visual competition between interface elements, the interface supports rapid identification of actionable insights without overwhelming the user.

## 6.2. Visual Presentation

A balanced and minimalistic color palette was adopted as the foundation of the visualization and interaction layer. The palette is deliberately kept simple so that digital twin visualizations remain visually distinct from the interface background across different contexts.

Light and dark modes are defined to assign inverse roles to background and text elements, preserving foreground and background separation, and visual comfort under varying lighting conditions.

## 6.3. Accessibility and Responsivity

The interface design adheres to web accessibility and readability principles, including WCAG contrast recommendations, to support usability across varying lighting conditions and display settings. Text sizes, spacing, and contrast levels are specified to compensate for age-related declines in visual acuity and cognitive flexibility \[5\].

To further reduce cognitive load, essential information is structured to be presented in a concise and visually separated manner. In addition, an AI-powered conversational assistant is planned as a core interaction mechanism to support users with varying levels of technological literacy \[6\].

![1](https://github.com/user-attachments/assets/fd5c8b42-1eda-4e1b-9b42-9a062d489852)
![3](https://github.com/user-attachments/assets/fe23ec5f-a1e3-43c0-bddd-2ffb5efc9d63)
![5](https://github.com/user-attachments/assets/60f315ad-8601-4e5c-b699-b2e8131b3718)
![7](https://github.com/user-attachments/assets/a20a2794-8dfb-4302-9956-b52e01834f55)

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

**\[5\]** Boot, W. R., et al. (2015). The challenges of aging and the importance of designing strictly for the user.

**\[6\]** Czaja, S. J., & Lee, C. C. (2007).

The impact of aging on access to technology.

Universal Access in the Information Society, 5(4), 341–349.

[https://www.researchgate.net/publication/220606716\_The\_impact\_of\_aging\_on\_access\_to\_technolog](https://www.researchgate.net/publication/220606716_The_impact_of_aging_on_access_to_technology)
