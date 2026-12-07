
Goal: Feature Engineering is possibly the most important element in data science. The best way to understand it is to use a real example.

In 1912, the RMS Titanic sank after colliding with an iceberg. Your team is acting as Forensic Data Analysts. Your goal is to build a predictive model that determines whether a passenger survived. Please open the titanic.csv file in module 6. Study it and Internalize it.

Follow the steps below. Your solution will be evaluated on your teams understanding on data cleaning and feature engineering (not a gen AI based solution!)  buildup. 

## 🛠️ Part 1: Documentation & Code (30 Points)

### Phase 1: The Raw Baseline (5 Points)

- **Task:** Select a classification model and metric for this survival prediction task.
    
- **Requirement:** Provide a 2-sentence technical justification for your model choice. Also, for your metrics used.  
    
- **The Score:** Load the data. For this initial run only, use numeric columns and avoid using columns with missing data for now. Record this **Raw Baseline** accuracy.
    

### Phase 2: Ordered Data Cleaning (5 Points)

- **Task:** Manually inspect the dataset and identify **5 specific cleaning steps** required to improve data quality. Execute the five cleaning steps.
    
- **Requirement:** List the steps in the exact sequence you will perform them. Provide a logical justification for why this specific **order of operations** is necessary.
    
- **Requirement:** Report the new accuracy score. Call it clean baseline.  Document the specific numerical change in performance compared to the Raw Baseline.

Note: Phase 2 is Cleaning as _improving existing data_ (imputation, outlier handling) while Phase 3 is Engineering as _creating new columns_ (extracting titles, combining family members).

### Phase 3: The Feature Engineered Improvements (10 Points)

- **Task:** Execute your 5 data engineering steps using a progressive build up. See the note in the video section. 
    
- **Requirement:** Report the new accuracy score. Document the specific numerical change in performance compared to the Clean Baseline.
    

### Phase 4: Reflective Journal (10 Points)

- **Task:** Write a professional reflection addressing:
    
    1. Which cleaning step had the most significant impact on model stability?
        
    2. Which engineered feature resulted in the highest incremental performance gain?
        
    3. Identify one instance where your hypothesis from exploration did not translate into a model improvement.
        

---

## 🎥 Part 2: Video Solution Demo (70 Points)

_Record a 10-minute walkthrough of your team’s solution process. You can skip the data cleaning part and start the recording from (Phase 3 in Part 1) feature engineering. This can help you use your 10 minutes well on feature engineering._ 

### 1. EDA Walkthrough (35 Points)

- **The Task:** Demonstrate the organic development of **5 feature engineering activities**. Hopefully many team members get a chance to present some feature engineering. 
    
- **Requirement:** For every feature created, you must present a specific graph (not code, if you are demoing from code, charts is where you explain). You must explain exactly what you observed in the visual data that compelled you to create that new feature.
    

### 2. The Feature Climb (25 Points)

- **The Task:** Show the incremental evolution of the model for feature engineering. 
    
- **Requirement:** You must add your 5 features **one at a time**. After each addition, run the model and display the updated result. The video must capture this "climb," showing how the model responds to each new piece of information.
    

### 3. Presentation & Narrative Quality (10 Points)

- **Requirement:** Focus on technical clarity, logical flow, and professional delivery. The narrative should focus on the "why" behind the data transformations rather than just reading code.
    

Part 3: As always, present a text or comment on which team member did what. 

[](https://eagleonline.hccs.edu/courses/341003/modules/items/24619696)

[](https://eagleonline.hccs.edu/courses/341003/modules/items/24619699)