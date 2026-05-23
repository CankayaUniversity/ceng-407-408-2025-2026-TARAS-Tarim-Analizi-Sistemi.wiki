# **1. Introduction**

   Modern agriculture is increasingly affected by climate variability, declining freshwater resources and sustainability challenges[[1]](#bookmark=id.ac58m5zbk22l). Many farmers still make irrigation and crop-management decisions based on intuition rather than systematic measurements, which reduces decision accuracy and leads to inefficient water use [[2]](#bookmark=id.j52fbtdspci9). Research also shows that improper irrigation practices can cause water loss and yield reduction, making data-driven decision support essential for future agricultural productivity[[3]](#bookmark=id.tvmn3xu7vz7s).

   Recent advances in digital agriculture offer viable solutions. IoT-based sensing systems provide continuous measurements of soil and environmental conditions [[4]](#bookmark=id.d5xkhockj132), while ML algorithms can analyze these data to generate accurate irrigation recommendations [[4]](#bookmark=id.d5xkhockj132). Digital twin technologies enable virtual representations of agricultural fields for real-time simulation and visualization [[5]](#bookmark=id.djjr96lczjlz) and later studies show that digital twins can significantly enhance field monitoring under dynamic conditions [[6]](#bookmark=id.z8m18he0sj5w). In parallel, computer-vision models have demonstrated strong performance in diagnosing plant diseases directly from leaf images [[7]](#bookmark=id.nb104mn0q958). TARAS platform brings these technologies together into a unified, farmer-oriented system that offers real-time field monitoring, irrigation prediction, disease assessment, and digital-twin visualization. The project aligns with Türkiye’s Twelfth Development Plan, which emphasizes AI-supported digital agriculture [[8]](#bookmark=id.nxmnnsruky9h), and also contributes to global sustainability objectives such as SDG 12, SDG 13, and SDG 15 [[9]](#bookmark=id.44nwr83548bc).

## **1.1. Background**

Agriculture has entered a new digital transformation phase often described as Agriculture 4.0, in which technologies such as IoT, artificial intelligence, robotics, and data-driven systems are expected to transform agricultural practices [[38]](#bookmark=id.mty1eugefp5l). Precision Agriculture, a key component of this era, relies on monitoring and responding to spatial and temporal field variability to optimize resource use [[4]](#bookmark=id.d5xkhockj132). IoT sensors enable real-time environmental monitoring, digital twins provide interactive virtual models of fields for prediction and analysis [[5]](#bookmark=id.djjr96lczjlz), and computer-vision systems support early disease recognition through image-based diagnosis [[7]](#bookmark=id.nb104mn0q958). TARAS builds on this technological landscape to create a unified platform tailored for real agricultural environments.

## **1.2. Problem Definition**

**Traditional Farming Limitations:** One of the major challenges in agriculture is that farmers struggle to make reliable, data-based decisions. Many still rely on intuition rather than systematic and evidence-based methods, which limits the accuracy of field management [[1]](#bookmark=id.ac58m5zbk22l). Although intuition has supported farming for generations, it is becoming less effective as climate patterns shift and soil conditions change. As a result, crops often fail to reach their full yield potential when decisions depend solely on historical experience.

**Resource Scarcity:** Water scarcity is one of the most critical constraints in agriculture today. Traditional irrigation methods frequently lead to over-watering, which wastes water and damages root systems or under-watering, which stunts plant growth. Studies show that inefficient or poorly timed irrigation can cause significant water loss and reduce productivity [[2]](#bookmark=id.j52fbtdspci9), [[3]](#bookmark=id.tvmn3xu7vz7s). Because soil moisture varies across fields and changes over time, static rule-based irrigation schedules cannot meet crop-specific requirements, leading to substantial inefficiencies in both water and energy use. **Disease Management Challenges:** Farmers commonly notice unusual visual changes in plants but cannot determine whether these differences indicate disease or harmless variation. This uncertainty can delay intervention or lead to unnecessary pesticide use. When early symptoms are subtle or unfamiliar, problems may be ignored until they become severe, or pesticides may be applied without need. Both outcomes increase production costs and negatively affect food safety and environmental health. Image-based decision-support systems can help address this uncertainty by allowing farmers to upload leaf images and receive automated analysis, improving early assessment and supporting timely, informed action [[7]](#bookmark=id.nb104mn0q958). **Data Quality & System Reliability Issues:** Even when farmers adopt technological tools, field data are often incomplete or inconsistent due to sensor drift, hardware faults, or communication failures. Soil-moisture probes may lose calibration over time, wireless connections may drop, and environmental fluctuations can distort sensor readings. Without proper validation, calibration, and anomaly-detection mechanisms, inaccurate data can mislead decision-making and become as harmful as intuition-based irrigation. **Lack of Accessible, Integrated Decision Support:** Many farms rely on fragmented digital tools, such as separate systems for sensors, irrigation controllers, weather forecasts, and crop health information. Because these systems do not communicate with each other, farmers, especially small-scale producers, struggle to benefit from advanced analytics. This fragmentation highlights the need for an integrated platform that combines real-time field monitoring, intelligent recommendations, visual explanations, and sustainability metrics within a single accessible system.

## **1.3. Scope of the Study**

The scope of TARAS covers the development of an end-to-end precision-agriculture platform. The system includes IoT-based soil-moisture and temperature sensing using battery-powered ESP32‑C6 sensor nodes that relay measurements over ESP-NOW to a mains-powered ESP32 gateway, which forwards them to the cloud over WiFi. It incorporates a secure cloud database for storing real-time and historical records, a calibrated rule-based irrigation engine that applies FAO-inspired crop coefficients together with a simplified evapotranspiration estimate, and computer-vision algorithms for disease identification.

The project further includes the design of a mobile application that provides farmers with moisture visualization through a digital twin, image-based disease assessment, and an AI-assisted decision interface. The system focuses on decision support rather than full automation, ensuring that farmers remain central to the decision-making process. It is intended to be low-cost, portable and scalable across various field configurations.

## **1.4. Aim and Contributions**

The aim of TARAS is to provide farmers with an intelligent, real-time agricultural assistant that can analyze environmental conditions, predict irrigation requirements, detect plant diseases from leaf images and visualize moisture distribution through digital twin. By bringing together IoT, ML, computer vision and cloud computing, the system offers a highly adaptive and user-centered approach that supports precision farming and sustainable resource management.

TARAS aims to optimize irrigation efficiency, reduce water and energy waste, enhance crop health monitoring, improve sustainability through carbon footprint tracking and provide farmers with actionable and explainable insights. **Contributions:** Recent advancements in smart agriculture highlight the value of combining IoT-based sensing with ML-driven decision systems to improve irrigation efficiency and field management. Studies show that data-driven decision systems using soil moisture, temperature, humidity and soil-type data can generate precise irrigation recommendations. Rather than relying on data-hungry predictive models, TARAS deliberately adopts a transparent, calibrated rule-based irrigation engine, favouring interpretability and robustness under intermittent connectivity, and pairs it with real-time digital-twin visualizations, enabling farmers to interpret moisture patterns through intuitive heatmaps, observe changes over time and identify areas requiring intervention more clearly. Beyond irrigation, TARAS incorporates computer-vision-based disease detection that allows farmers to upload leaf images through the mobile app. These images are processed using CNN models that classify disease symptoms and provide actionable assessments, reducing the need for expert diagnosis. The platform also addresses sustainability by integrating carbon-footprint metrics, estimating emissions based on pump energy usage, fertilizer inputs and fuel.

# **2. IoT Sensor Node Architecture**

   The foundation of any smart farming system is the ability to collect accurate environmental data from the field [[10]](#bookmark=id.1dz2p0r6cn6j). The literature emphasizes that hardware in agriculture must be low-power, durable, and cost-effective.

## **2.1. Microcontroller Selection: Fully Wireless ESP32**

In the realm of agricultural IoT, the primary engineering challenge is maximizing the operational lifespan of battery-powered nodes. Zhang and Meng (2021) highlight that energy efficiency is the most critical factor for the economic viability of precision agriculture, as frequent battery replacements increase labor costs significantly [[11]](#bookmark=id.odttgnp1anry), and using wired technology introduces complexity most fields are not suited to deal with.

While earlier projects successfully utilized standard ESP32 or ESP8266 modules, recent literature indicates a shift toward more specialized architectures. Recent studies in wireless sensor networks have begun favoring efficient architectures for their superior power-to-performance ratio. For example, a study by Irga et al. (2023) implemented agricultural monitoring nodes noting a significant reduction in standby power consumption compared to traditional controllers [[12]](#bookmark=id.pyd6fnkczh9). Building on these findings, TARAS adopts a two-tier wireless architecture rather than connecting every node to WiFi. Battery-powered ESP32‑C6 sensor nodes spend almost all of their time in deep sleep and communicate over ESP-NOW (Espressif's low-power, connectionless 2.4 GHz protocol) to a single mains-powered ESP32 gateway, which is the only device that maintains a WiFi connection and forwards readings to the cloud over HTTPS. Because the nodes never associate with an access point, they avoid the substantial energy cost of the WiFi handshake and TLS setup, extending battery life to months while keeping each node simple and inexpensive. This directly addresses the energy-efficiency imperative that Mohd Khalid et al. (2024) identify as critical for continuous year-round field monitoring [[13]](#bookmark=id.7h4a5ou9yxyr). Another advantage of using ESP32 is its support of the I²C (Inter-Integrated Circuit) Communication Interface, which is a widely used two-wire communication interface designed for low-power embedded systems. I²C enables multiple digital sensors to communicate with the ESP32 over a shared SDA (data) and SCL (clock) bus, reducing wiring complexity and supporting scalable node designs. Its address-based structure allows several sensors to operate simultaneously, making it particularly suitable for multi-parameter agricultural monitoring. The protocol's low latency and efficient power consumption make it ideal for continuous field measurements where reliability and simplicity are critical[[14]](#bookmark=id.hjnw2d9wxty5).

## **2.2. Sensing Technologies: Capacitive vs. Resistive**

Accurate irrigation depends entirely on accurate soil moisture readings. Historic literature often cited "resistive" sensors, which measure moisture by passing an electric current through the soil [[15]](#bookmark=id.7dzqs8nko3ph). However, engineering studies have documented a major limitation of resistive sensors: the DC current flowing through the electrodes can cause electrolysis and electrode wear/corrosion, reducing long-term measurement reliability [[16]](#bookmark=id.f4go3y93bxb6).

To address this limitation, modern soil-moisture monitoring systems often use capacitive soil moisture sensors. These sensors estimate soil water content by measuring changes in the dielectric properties of the soil rather than relying on direct electrical conduction through metal probes. Since capacitive designs avoid the electrode-wear problem associated with resistive probes, they are more suitable for automated and long-term soil moisture monitoring when properly calibrated [[16]](#bookmark=id.f4go3y93bxb6), [[17]](#bookmark=id.jyne2wx6nycw). Similarly, for air metrics, digital sensors like the SHT series sensors are preferred over analog thermistors because they provide calibrated digital output, eliminating errors caused by electrical noise in the wires [[18]](#bookmark=id.2lv07ryx6wta).

## **2.3. Sensor Calibration**

Proper calibration of soil moisture sensors is essential for accurate readings. TARAS employs a simple min-max calibration procedure that can be performed in the field. Using two reference samples, completely dry soil and fully saturated (muddy) soil, the sensor's raw analog values are mapped to the 0-100% moisture range. This calibration data is stored and applied to all subsequent readings. This approach ensures that sensors remain accurate across different soil types.

# **3. Cloud Computing and Data Management**

   Handling the influx of data from the field requires a scalable and organized backend system.

## **3.1. Structured Database Design (PostgreSQL)**

Agricultural data is primarily "Time-Series Data" (e.g., specific moisture values recorded at specific times). While flexible NoSQL databases are popular for web apps, scientific apps usually prefer Relational Databases like **PostgreSQL** for their strict structure and reliability. It is ACID-compliant, meaning it guarantees data validity even in the event of errors or power failures [[35]](#bookmark=id.fvbz2ytnm6o8). Sensor telemetry in particular is stored as an append-only time-series log: once a reading is written it is never edited, preserving an immutable record of field conditions that is valuable for later analysis. Operational entities such as zones, tracking folders and irrigation jobs use conventional relational updates, with soft-deletion, a deleted flag and timestamp rather than a hard delete, so that historical context is retained even when a record is removed from the active view.

# **4. Irrigation Recommendation**

   Determining when to irrigate crops is primarily a decision-making problem that depends on accurately interpreting soil-moisture dynamics and environmental conditions. Traditional irrigation controllers often rely on fixed schedules or simple threshold-based rules, which can lead to inefficient water use when field conditions vary over time. In this system, irrigation decisions are generated using a calibrated rule-based approach that evaluates time-series soil-moisture trends together with environmental conditions and field-specific parameters. By analyzing moisture-level thresholds and rate-of-change behavior, the method adapts irrigation timing and duration/amount without relying on large historical datasets or complex predictive models. Compared to ML-based solutions, this rule-based method offers improved transparency, lower computational complexity and greater robustness in environments with limited data availability or intermittent connectivity.

# **5. Artificial Intelligence and Machine Learning**

   Collecting data is only useful if it leads to better decisions. AI is used to process raw numbers into actionable advice.

## **5.1. Computer Vision for Disease Detection (CNNs)**

Identifying plant diseases early can prevent significant yield losses; however, expert agronomists are not always readily available [[7]](#bookmark=id.nb104mn0q958). To address this challenge, we employ CNNs, which are deep learning models specifically designed for image analysis. By training a CNN on large-scale datasets containing images of both healthy and diseased plant leaves, the model learns to identify discriminative visual patterns such as color variations, texture irregularities, and lesion structures associated with different plant diseases. In this study, disease classification is performed by an ensemble of three complementary backbones evaluated server-side: a ConvNeXtV2 convolutional network [[33]](#bookmark=id.6w23yina0dda) and two Swin Transformer models of differing capacity [[32]](#bookmark=id.2a5yty6tpr6k). Convolutional and attention-based architectures capture different visual cues, local texture and lesion structure versus longer-range spatial context, so averaging their softmax outputs yields a more robust diagnosis than any single model. This ensemble produces the authoritative result returned to the farmer, across 14 disease classes spanning seven crops. Because running three large models is infeasible on a phone, TARAS also ships a single compact EfficientNet‑B0 on the device through knowledge distillation [[34]](#bookmark=id.8foc8mav0iqw): the ensemble acts as a "teacher" whose soft predictions train the smaller "student" to approximate its accuracy at a fraction of the size. EfficientNet's compound scaling strategy, which uniformly balances depth, width and resolution, makes the student highly efficient for on-device inference [[19]](#bookmark=id.qhx0q0gjpo97). This edge–cloud split gives farmers instant feedback while framing a leaf, with the server ensemble providing the final, higher-accuracy assessment.

## **5.2. Large Language Models**

To translate complex analytical outputs into actionable guidance for farmers, TARAS integrates an LLM within an interactive chatbot interface. This component acts as the system’s communication layer, interpreting sensor data, historical irrigation records and computer vision findings to generate clear and context-aware explanations.

Recent research highlights that LLMs can support agricultural decision-making by translating complex agronomic information into natural-language explanations and advisory responses that are easier for farmers to understand [[20]](#bookmark=id.7sp7noibvijy). Instead of presenting users with raw numerical values, the LLM-equipped assistant provides meaningful insights. Rather than relying on model fine-tuning, the assistant is implemented as an agentic, tool-calling system. When a farmer asks a question, the underlying model autonomously decides which backend tools to invoke, like retrieving live sensor readings, irrigation history, disease-detection results, carbon summaries and active alerts, and grounds its natural-language answer in the data those tools return. This tool-use loop keeps responses accurate and current with the live state of the field without any retraining, while a cached system prompt supplies agronomic context. In this way the assistant turns raw numerical data into clear, context-aware explanations, transforming TARAS into a transparent, reliable, and user-friendly agricultural advisor.

# **6. Visualization and Digital Twins**

   The interface between the human and the machine is just as important as the technology itself.

## **6.1. Reducing Cognitive Load with Digital Twins**

"Cognitive Load" refers to how much mental effort is needed to understand information. Research indicates that standard spreadsheets impose a high cognitive load, whereas visual maps reduce this load significantly [[21]](#bookmark=id.kh4hyw1fgw75). The concept of the digital twin involves creating a 3D virtual replica of the physical field. Research suggests that visualizing data spatially, such as a 3D heat map where dry areas glow red, allows farmers to identify problem zones much faster than reading lists of numbers [[22]](#bookmark=id.do2tr5wwp7d). To make this accessible, React Native is used to build a cross-platform mobile app, ensuring the tool works on the smartphones farmers already own.

# **7. Mobile Application**

   Mobile apps have emerged as one of the most widely adopted interfaces in smart agriculture systems. Studies highlight that mobile platforms make complex IoT and AI infrastructures accessible by presenting field information directly to farmers in real time. They support continuous monitoring, rapid decision making, and convenient data entry, which makes them a practical tool for field operations where desktop interfaces are rarely available [[23]](#bookmark=id.1gf56k9aalzp).

## **7.1. Mobile Applications in Agriculture**

Recent smart-agriculture research emphasizes the role of mobile apps as the primary interaction layer between farmers and digital farming systems. Mobile tools frequently act as gateways for sensor networks, cloud platforms and ML models. Literature also notes that mobile interfaces significantly increase technology adoption among farmers, especially when the design is simple and the recommendations are easy to interpret [[23]](#bookmark=id.1gf56k9aalzp).

## **7.2. Mobile App in TARAS**

Within this literature landscape, the TARAS mobile app follows the same principles identified in prior studies. It functions as the primary interface through which farmers receive sensor readings, irrigation recommendations, and disease analysis results. The app also includes a 3D digital-twin visualization that represents moisture distribution spatially. By combining monitoring, prediction, disease assessment and spatial visualization into a single platform, TARAS addresses the fragmentation noted in current literature and provides a unified decision-support tool aligned with modern precision-agriculture practices.

## **7.3. Technology Stack**

The technological choices used in the TARAS mobile app reflect practices recommended in mobile and IoT literature. **React Native** is widely adopted for agricultural applications because it enables cross-platform deployment on Android and iOS, which is essential given the diversity of devices in rural areas [[24]](#bookmark=id.t3iiss1cqq6x). Expo simplifies development and maintenance processes by managing native modules and supporting incremental updates, which is useful for systems deployed in field environments with limited technical infrastructure [[37]](#bookmark=kix.6xwvrzfxf82k).

For visualization, **React Three Fiber** allows efficient rendering of 3D elements on mobile devices[[36]](#bookmark=kix.9iten7gwihsw), supporting interactive digital-twin displays similar to those explored in recent spatial agriculture studies [[22]](#bookmark=id.do2tr5wwp7d). The data exchange between the mobile client and the cloud backend uses a simple request–response API model, which is frequently adopted in smart farming architectures for real-time synchronization.

# **8. Ecological Impact**

   Technology must also serve environmental goals. Modern agriculture is under pressure to reduce its environmental impact, in line with UN Sustainable Development Goals 12 and 13 [[9]](#bookmark=id.44nwr83548bc). Literature suggests that IoT systems are uniquely positioned to automate sustainability tracking. By monitoring exactly how long water pumps run and how much resource is consumed, the system can calculate a real-time **Carbon Footprint**. This moves sustainability from a vague concept to a measurable metric [[25]](#bookmark=id.e6sahzqo36sb).

## **8.1. Water Consumption**

The TARAS system supports responsible resource use by ensuring irrigation is applied only when and where necessary, aligning with Goal 12. By replacing uniform, schedule-based watering with sensor-driven and algorithm-optimized recommendations, TARAS reduces water waste, nutrient runoff, and the environmental footprint of agriculture. This precision also lowers pumping energy needs, reducing operational emissions and supporting Goal 13. Through Digital Twin visualizations and adaptive decision support, farmers can monitor consumption, identify inefficiencies, and adopt more sustainable long-term practices, strengthening resource responsibility and climate resilience.

## **8.2. Carbon Footprint**

Agriculture is one of the most significant contributors to global greenhouse gas (GHG) emissions, accounting for approximately one-fifth of total anthropogenic emissions [[26]](#bookmark=id.f664wvfqebi). The main sources include fertilizer production and application, energy consumption for irrigation and machinery, livestock management, and soil-based emissions such as nitrous oxide (N₂O) from nitrogen fertilizers and methane (CH₄) from organic decomposition. These emissions, when expressed as carbon dioxide equivalents (CO₂e), constitute the carbon footprint of agricultural production. Understanding and reducing this footprint has become a major focus in achieving the United Nations Sustainable Development Goals (SDGs), particularly Goal 12 (Responsible Consumption and Production) and Goal 13 (Climate Action).

Recent studies indicate that digital and IoT-based farming systems can play a transformative role in mitigating agricultural greenhouse gas emissions. Precision irrigation systems that utilize real-time soil-moisture and climate sensing enable farmers to reduce unnecessary water use and the associated energy required for pumping, thereby decreasing CO₂ emissions [[27]](#bookmark=id.fw1kfmd0ri37). Similarly, IoT-supported fertilization and nutrient-management approaches help align nitrogen application with actual crop demand, preventing overuse and limiting nitrous oxide (N₂O) emissions, one of the most potent agricultural greenhouse gases [[28]](#bookmark=id.s8yjca2eylop). Overall, these digital and sensor-driven strategies improve resource efficiency and contribute to more sustainable agricultural production [[29]](#bookmark=id.u67tg62llzae). By integrating this functionality into a mobile app, farmers can view their estimated emissions and identify the main contributing factors. Within TARAS, this allows users to enter their input data and instantly calculate their farm’s carbon footprint. The module supports sustainability awareness and provides actionable insights for emission reduction strategies, reinforcing the system’s contribution to climate action (Goal 13) and responsible production (Goal 12).

# **9. Related Work**

   To design the TARAS platform, we analyzed several existing systems and research projects. While many solutions exist, they typically solve only one part of the problem. This section discusses related works and how they influenced our design choices.

## **9.1. Single-Purpose Smart Irrigation Systems**

   A significant amount of research focuses solely on automating water pumps.

* **The Study:** A prominent study by Nawandar & Satpute (2019) developed a low-cost IoT system using simple neural networks to schedule irrigation based on soil data [[30]](#bookmark=kix.rr0e3xeu1e5y).
* **Limitation:** While effective at saving water, this system operates in a vacuum. It assumes the plant is healthy. If a plant is attacked by a fungus, it might need less water or a chemical treatment, not just standard irrigation. The system had no way of "seeing" the plant's health.
* **Effect on TARAS:** This influenced us to build a hybrid system. TARAS combines soil sensors with camera-based disease detection so decisions are made based on the whole picture, not just the soil moisture level.

## **9.2. Standalone Disease Detection Applications**

On the other side of the spectrum, there is extensive research on using AI to spot diseases.

* **The Study:** The most famous work in this field is by Mohanty et al. (2016), who trained Deep Learning models on the PlantVillage dataset [[7]](#bookmark=id.nb104mn0q958).
* **Limitation:** While scientifically impressive, this approach was purely diagnostic. It tells the farmer "You have Apple Scab," but it doesn't link that information to the farm's environmental history. Was the disease caused by over-watering? The app couldn't say because it didn't have access to soil data.
* **Effect on TARAS:** This taught us that context matters. In TARAS, when a disease is detected, the system can cross-reference it with historical humidity logs to help explain why the outbreak happened.

## **9.3. High-End Digital Twins**

  Finally, we looked at existing "Digital Twin" concepts.

* **The Study:** Pylianidis et al. (2021) introduced the concept of digital twins in agriculture and discussed how digital representations of agricultural systems can support monitoring, simulation, and decision-making[[31]](#bookmark=id.3gt4usz2wtix).
* **Limitation:** These systems are extremely complex, expensive, and require powerful desktop computers. They are designed for industrial agronomists, not for a typical farmer standing in a field with a phone.
* **Effect on TARAS:** This defined our Mobile-First strategy. We chose technologies like React Native and low-poly 3D rendering to ensure our Digital Twin works smoothly on a standard smartphone, making the technology accessible to regular farmers.

# **10. Conclusion and Research Gap**

However, a clear gap remains: most current solutions work in isolation, focusing either on irrigation control or disease detection, while often lacking user-friendly visualization for small-scale farmers. Few also track sustainability metrics such as carbon footprints alongside agronomic data. Therefore, a unified, low-cost mobile platform combining real-time sensing, AI-driven predictions, and visual analytics is needed. TARAS aims to fill this gap with an end-to-end solution tailored to these needs.

# **11. References**

[1] H. Turral, J. Burke, and J.-M. Faurès, Climate Change, Water and Food Security. Rome, Italy: Food and Agriculture Organization of the United Nations, 2011. [Online]. Available: https://www.fao.org/4/i2096e/i2096e.pdf

[2] G. Ganjegunte and J. Clark, “Improved irrigation scheduling for freshwater conservation in the desert southwest U.S.,” Irrigation Science, vol. 35, no. 4, pp. 315–326, Jul. 2017, doi: 10.1007/s00271-017-0546-8.

[3] X. Chen, Z. Qi, D. Gui, Z. Gu, L. Ma, F. Zeng, L. Li, and M. W. Sima, “A model-based real-time decision support system for irrigation scheduling to improve water productivity,” Agronomy, vol. 9, no. 11, Art. no. 686, Nov. 2019, doi: 10.3390/agronomy9110686.

[4] A. Soussi, E. Zero, R. Sacile, D. Trinchero, and M. Fossa, "Smart Sensors and Smart Data for Precision Agriculture: A Review," *Sensors*, vol. 24, no. 8, p. 2647, 2024.

[5] R. Zhang, H. Zhu, Q. Chang, and Q. Mao, “A Comprehensive Review of Digital Twins Technology in Agriculture,” Agriculture, vol. 15, no. 9, Art. no. 903, Apr. 2025, doi: 10.3390/agriculture15090903.

[6] T. Y. Melesse, “Digital twin-based applications in crop monitoring,” Heliyon, vol. 11, no. 2, Art. no. e42137, Jan. 2025, doi: 10.1016/j.heliyon.2025.e42137.

[7] S. P. Mohanty, D. P. Hughes, and M. Salathé, "Using Deep Learning for Image-Based Plant Disease Detection," *Frontiers in Plant Science*, vol. 7, p. 1419, 2016.

[8] Republic of Türkiye, "Twelfth Development Plan (2024–2028)," Presidency of Strategy and Budget, Ankara, 2023.

[9] United Nations, "Transforming our world: the 2030 Agenda for Sustainable Development," A/RES/70/1, 2015.

[10] T. Ojha, S. Misra, and N. S. Raghuwanshi, "Wireless sensor networks for agriculture: The state-of-the-art in practice and future challenges," *Computers and Electronics in Agriculture*, vol. 118, pp. 66–84, 2015.

[11] B. Zhang and L. Meng, "Energy Efficiency Analysis of Wireless Sensor Networks in Precision Agriculture Economy," *Scientific Programming*, vol. 2021, Article ID 8346708, 2021.

[12]  I. Irga, F. R. I. Mariati, and A. Zuchriadi, “Analysis of Power Consumption Efficiency of ESP Microcontroller Operation in the Implementation of IoT-Based Agricultural Monitoring Systems,” in Proc. 2023 10th International Conference on ICT for Smart Society (ICISS), Bandung, Indonesia, 2023, pp. 1–5, doi: 10.1109/ICISS59129.2023.10291944.

[13] N. K. M. Khalid, N. Jamal, F. Mustafa, N. A. Zambri, and M. S. R. Abdullah, “Solar Power IoT Based Smart Agriculture System Using NodeMCU ESP32,” Progress in Engineering Application and Technology, vol. 5, no. 1, pp. 95–102, Jun. 2024, doi: 10.30880/peat.2024.05.01.010.

[14] Espressif Systems, "Inter-Integrated Circuit (I2C)," ESP-IDF API Reference. https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/i2c.html

[15] E. T. Engman, "Soil Moisture," in *Remote Sensing in Hydrology and Water Management*, G. A. Schultz and E. T. Engman, Eds. Berlin, Heidelberg: Springer, 2000, pp. 197–216.

[16] H. Koyuncu, B. Gunduz, and B. Koyuncu, “Construction of 3D Soil Moisture Maps in Agricultural Fields by Using Wireless Sensor Communication,” Gazi University Journal of Science, vol. 34, no. 1, pp. 84–98, Mar. 2021, doi: 10.35378/gujs.720778.

[17] E. A. A. D. Nagahage, I. S. P. Nagahage, and T. Fujino, “Calibration and Validation of a Low-Cost Capacitive Moisture Sensor to Integrate the Automated Soil Moisture Monitoring System,” Agriculture, vol. 9, no. 7, Art. no. 141, Jul. 2019, doi: 10.3390/agriculture9070141.

[18] Sensirion AG, "Datasheet SHT3x-DIS: Humidity and Temperature Sensors," Version 6.0, Sensirion AG, Stäfa, Switzerland, 2023.

[19] M. Tan and Q. V. Le, "EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks," in Proc. 36th Int. Conf. Machine Learning (ICML), 2019, pp. 6105–6114.

[20] T. A. Shaikh, T. Rasool, K. Veningston, and S. M. Yaseen, “The role of large language models in agriculture: harvesting the future with LLM intelligence,” Progress in Artificial Intelligence, vol. 14, pp. 117–164, 2025, doi: 10.1007/s13748-024-00359-4.

[21] S. A. L. S. Kummar, F. S. Al-Aani, H. Kahtan, M. J. Darr, and H. Al-Bashiri, “Data Visualisation for Smart Farming Using Mobile Application,” International Journal of Computer Science and Network Security, vol. 19, no. 11, pp. 1–7, Nov. 2019. [Online]. Available: http://paper.ijcsns.org/07_book/201911/20191101.pdf

[22] C. Verdouw et al., "Digital twins in smart farming," *Agricultural Systems*, vol. 189, p. 103046, 2021.

[23] S. Mandal, A. Yadav, F. A. Panme, K. M. Devi, and S. Kumar S. M., “Adaption of smart applications in agriculture to enhance production,” Smart Agricultural Technology, vol. 7, Art. no. 100431, Mar. 2024, doi: 10.1016/j.atech.2024.100431.

[24] Meta Platforms, Inc., “React Native,” React Native Documentation. Accessed: May 21, 2026. [Online]. Available: [https://reactnative.dev/](https://reactnative.dev/)

[25] H. Tyagi, S. Samant, A. Singh, P. K. Goel, V. Balyan, and R. Devi, “IoT-Based Real-Time Carbon Monitoring in Urban and Agricultural areas,” in Advanced Systems for Monitoring Carbon Sequestration, H. M. Pandey, P. K. Goel, V. Balyan, and S. P. Yadav, Eds. Hershey, PA, USA: IGI Global Scientific Publishing, 2025, pp. 375–410, doi: 10.4018/979-8-3373-2091-5.ch016.

[26] A. Mahato, "Greenhouse gas emission from agriculture and their mitigation strategies," *International Journal of Agriculture Extension and Social Development*, vol. 7, no. 7, pp. 188–198, 2024.

[27] E. A. Abioye et al., "Precision irrigation management using machine learning and digital farming solutions," *AgriEngineering*, vol. 4, no. 1, pp. 70–103, 2022.

[28] D. Neocleous, G. Kotsiras, and G. K. Georgiou, "Applying IoT sensor‐based ferti-irrigation practices to enhance water and nutrient use efficiency in intensive potato cropping systems," *Frontiers in Agronomy*, vol. 7, 2025.

[29] S. Getahun, H. Kefale, and Y. Gelaye, “Application of precision agriculture technologies for sustainable crop production and environmental sustainability: A systematic review,” The Scientific World Journal, vol. 2024, no. 1, Art. no. 2126734, 2024, doi: 10.1155/2024/2126734.

[30] N. K. Nawandar and V. R. Satpute, “IoT based low cost and intelligent module for smart irrigation system,” Computers and Electronics in Agriculture, vol. 162, pp. 979–990, Jul. 2019, doi: 10.1016/j.compag.2019.05.027.

[31] C. Pylianidis, S. Osinga, and I. N. Athanasiadis, “Introducing digital twins to agriculture,” Computers and Electronics in Agriculture, vol. 184, Art. no. 105942, May 2021, doi: 10.1016/j.compag.2020.105942.

[32] Z. Liu, Y. Lin, Y. Cao, H. Hu, Y. Wei, Z. Zhang, S. Lin, and B. Guo, “Swin Transformer: Hierarchical Vision Transformer using Shifted Windows,” in Proc. IEEE/CVF Int. Conf. Computer Vision (ICCV), Montreal, QC, Canada, 2021, pp. 10012–10022, doi: 10.1109/ICCV48922.2021.00986.

[33] S. Woo, S. Debnath, R. Hu, X. Chen, Z. Liu, I. S. Kweon, and S. Xie, “ConvNeXt V2: Co-designing and Scaling ConvNets with Masked Autoencoders,” in Proc. IEEE/CVF Conf. Computer Vision and Pattern Recognition (CVPR), Vancouver, BC, Canada, 2023, pp. 16133–16142.

[34] G. Hinton, O. Vinyals, and J. Dean, “Distilling the Knowledge in a Neural Network,” in Proc. NIPS Deep Learning and Representation Learning Workshop, 2015.

[35] M. Kleppmann, Designing Data-Intensive Applications: The Big Ideas Behind Reliable, Scalable, and Maintainable Systems. Sebastopol, CA, USA: O’Reilly Media, 2017.

[36] pmndrs, “React Three Fiber Documentation.” Accessed: May 21, 2026. [Online]. Available: https://r3f.docs.pmnd.rs/

[37] Expo, “EAS Update,” Expo Documentation. Accessed: May 21, 2026. [Online]. Available: https://docs.expo.dev/eas-update/introduction/

[38] Food and Agriculture Organization of the United Nations, “The digital revolution and its potential to transform the use of machinery and agricultural practices,” in *The State of Food and Agriculture 2022*. Rome, Italy: FAO, 2022. [Online]. Available: [https://www.fao.org/3/cb9479en/online/sofa-2022/digital-revolution-agricultural-practices.html](https://www.fao.org/3/cb9479en/online/sofa-2022/digital-revolution-agricultural-practices.html)
