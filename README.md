# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE:  4.12.26                                                                          
### REGISTER NUMBER : 21223240042

### Aim: To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting 

## EXPLANATION

### Use Case: IoT-Based Smart Irrigation System

Agriculture requires proper water management to improve crop growth and productivity. Traditional irrigation methods often waste water because farmers may not know the exact moisture level of the soil.

An IoT-based smart irrigation system uses soil moisture sensors, temperature sensors, water pumps, and microcontrollers to monitor field conditions and control water supply automatically.

### Main Objectives

- Monitor soil moisture levels in real time.
- Reduce unnecessary water usage.
- Automatically control water pumps.
- Improve crop growth and productivity.
- Reduce manual work for farmers.
- Provide efficient water management.
  
## PROCEDURE

### Step 1: Define the Scenario and Use Cases

**Scenario 1: Smart Irrigation**

A farmer wants to develop an automated irrigation system that monitors soil moisture and supplies water to crops only when required.

**Target Audience:** Farmers, agricultural engineers, and smart agriculture developers.


### Step 2: Identify Prompt Patterns for Each Design Aspect

## 1. Zero-shot Prompting

**Definition:**

Zero-shot prompting is a technique where an AI model is given a task without providing any examples.

**Prompt:**

Explain how a smart irrigation system works. Describe how soil moisture sensors monitor soil conditions, how water pumps are controlled automatically, and how this system helps reduce water wastage.

**Output:**

A smart irrigation system uses soil moisture sensors to measure the water content in the soil.

When the moisture level becomes lower than the required value, the system sends a signal to the controller.

The controller automatically activates the water pump and supplies water to the crops.

When the required moisture level is reached, the pump is switched off.

This system reduces water wastage, saves time, and improves agricultural productivity.

Zero-shot prompting provides a direct solution without requiring examples.

## 2. Few-shot Prompting

**Definition:** Few-shot prompting provides a few examples to the AI model before asking it to perform a similar task.

**Prompt:**

Identify the agricultural problem and suggest an IoT-based solution using the following examples.

**Example 1:**

Problem: Low soil moisture.

Solution: Install soil moisture sensors to detect dry soil and automatically activate the water pump.

**Example 2:**

Problem: Excessive water usage.

Solution: Use automatic irrigation controllers to supply water only when required.

**Now answer:**

Problem: Farmers are unable to monitor soil moisture levels regularly.

Suggest an appropriate IoT-based solution.

**OUTPUT:**

Solution: Install IoT-based soil moisture sensors in agricultural fields. These sensors continuously measure the moisture content of the soil and send the information to a microcontroller.

The controller analyzes the moisture level and automatically operates the water pump when the soil becomes dry. This helps farmers monitor soil conditions and provide water whenever necessary.

## 3. Chain of Thought Prompting

**Definition:** Chain of Thought prompting encourages the AI model to solve a complex problem through logical intermediate steps.

**Prompt:**

A farmer faces problems such as water wastage, irregular irrigation, and difficulty monitoring soil moisture.

Analyze the problem systematically:

1. Identify the major causes of water wastage.
2. Explain how soil moisture sensors monitor soil conditions.
3. Describe how a microcontroller controls the water pump.
4. Explain how automatic irrigation works.
5. Suggest methods to reduce water consumption.
6. Provide a final solution to improve irrigation efficiency.

**OUTPUT:**

1. **Major Causes:** Traditional irrigation methods, overwatering, and lack of soil moisture monitoring cause water wastage.

2. **Soil Monitoring:** Install soil moisture sensors to measure the water content in the soil.

3. **Controller Operation:** Use an Arduino or ESP32 microcontroller to receive sensor data and control the water pump.

4. **Automatic Irrigation:** When the soil becomes dry, the controller switches ON the pump. When sufficient moisture is reached, it switches OFF the pump.

5. **Water Conservation:** Supply water only when required and avoid unnecessary irrigation.

6. **Final Solution:** Implement an IoT-based smart irrigation system using sensors, microcontrollers, and automatic water pumps to improve water management and crop productivity.

## 4. Persona Pattern

**Definition:** Persona prompting instructs the AI model to respond from a specific professional role or identity.

**Prompt:**

Act as an experienced Agricultural Engineer specializing in smart farming and IoT technologies.

A farmer wants to develop an automatic irrigation system to reduce water wastage and improve crop productivity.

As an agricultural engineer, recommend suitable sensors, microcontrollers, water pumps, and IoT technologies. Explain how these components work together to automate irrigation.

**OUTPUT:**

As an Agricultural Engineer, I recommend implementing an IoT-based smart irrigation system using the following components:

- **Soil Moisture Sensor:** Measures the moisture content in the soil.
- **Temperature Sensor:** Monitors the surrounding temperature.
- **ESP32 Microcontroller:** Receives sensor data and controls irrigation.
- **Water Pump:** Supplies water to the agricultural field.
- **IoT Platform:** Displays sensor readings and irrigation status.

The soil moisture sensor sends data to the ESP32 controller. When the moisture level becomes low, the controller activates the water pump. Once sufficient moisture is reached, the pump is switched OFF.

This system reduces water wastage, saves labour, and improves irrigation management.

## 5. Reverse Prompting

**Definition:** Reverse prompting is a technique in which the AI model asks questions to collect the necessary requirements before generating a suitable solution.

**Prompt:**

I want to develop an IoT-based smart irrigation system for agricultural fields.

Before suggesting a solution, ask me five important questions about:

1. Type of crop being cultivated.
2. Size of the agricultural field.
3. Soil moisture monitoring requirements.
4. Available budget and water supply.
5. Required sensors and microcontrollers.

After collecting my answers, generate a suitable smart irrigation system design.

**OUTPUT:**

The AI asks the following questions:

1. Which type of crop are you planning to cultivate?
2. What is the total size of your agricultural field?
3. How frequently do you want to monitor soil moisture?
4. What is your available budget for implementing the system?
5. Which water source will be used for irrigation?

Based on the answers, the AI can recommend suitable sensors, controllers, water pumps, and an irrigation system design.

## 6. Graph Prompting

**Definition:** Graph prompting represents information through connected nodes and relationships to explain the structure and workflow of a system.

**Prompt:**

Create a graph representation of an IoT-based smart irrigation system. Show the relationships between soil moisture sensors, temperature sensors, microcontrollers, IoT platforms, water pumps, and agricultural fields. Explain how information flows between these components.

**OUTPUT:**

```text
          Soil Moisture Sensors
                   |
                   v
            Temperature Sensor
                   |
                   v
             ESP32 Controller
                   |
                   v
              IoT Platform
                   |
                   v
             Data Analysis
                   |
             +-----+-----+
             |           |
             v           v
        Low Moisture   Sufficient
             |         Moisture
             v           |
        Pump ON          v
             |         Pump OFF
             v
       Water Supply
             |
             v
       Agricultural Field
             |
             v
       Improved Irrigation
```

**Explanation:**

Soil moisture and temperature sensors collect information from the agricultural field. The data is sent to the ESP32 controller for processing.

The controller checks the soil moisture level. If the soil is dry, the water pump is switched ON. If sufficient moisture is available, the pump remains OFF.

This process helps automate irrigation and reduce unnecessary water usage.

## 7. Active Prompting

**Definition:**

Active prompting is a technique in which the AI system identifies missing information and asks relevant questions to improve the accuracy of its response.

**Prompt:**

Help me design an IoT-based smart irrigation system.

First, identify the missing information required for the design.

Ask relevant questions about:

1. Type of crops.
2. Soil moisture requirements.
3. Size of the agricultural field.
4. Water source and pump capacity.
5. Available sensors and budget.

Use my answers to generate an improved irrigation plan.

If any important information is missing, ask additional questions before finalizing the solution.

**Output:**

The AI identifies the following information requirements:

1. Type of crops and their water requirements.
2. Soil type and moisture level.
3. Total area of the agricultural field.
4. Water source and pump capacity.
5. Required IoT sensors and available budget.

After collecting the required information, the AI generates a customized smart irrigation plan with suitable sensors, controllers, and automatic water management methods.

Active prompting helps improve the quality of the final solution by identifying missing requirements.

## Step 3: Compare Different AI Tools

The generated prompts can be tested using the following AI tools:

1. ChatGPT
2. Google Gemini
3. Microsoft Copilot
4. Claude AI

Compare the generated responses based on reasoning ability, correctness of the solution, and token usage.

The same prompts should be provided to each AI tool to maintain a fair comparison.

## Step 4: Evaluation Using Rubrics

The responses are evaluated using the following rubric.

| Evaluation Criteria | Marks |
|---|---:|
| Reasoning | 5 |
| Correctness | 5 |
| Token Usage | 5 |
| **Total** | **15** |

### Evaluation Scale

- 5 - Excellent
- 4 - Very Good
- 3 - Good
- 2 - Average
- 1 - Poor

### Evaluation Table

| Prompt Pattern | Reasoning | Correctness | Token Usage |
|---|---:|---:|---:|
| Zero-shot Prompting | 4 | 5 | 5 |
| Few-shot Prompting | 5 | 5 | 4 |
| Chain of Thought | 5 | 5 | 3 |
| Persona Pattern | 4 | 5 | 4 |
| Reverse Prompting | 4 | 4 | 4 |
| Graph Prompting | 5 | 5 | 3 |
| Active Prompting | 5 | 4 | 3 |

**Note:** The scores are illustrative sample evaluations. Actual scores should be assigned after testing the prompts using the selected AI tools. For Token Usage, a higher score indicates that fewer tokens were used to generate a complete and correct response.

# Result: The various types of Prompts are executed successfully with generated the report.
