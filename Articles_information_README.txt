================================================================================
README: Dataset Description for Systematic Review of AI in ILDs/IPF
================================================================================

OVERVIEW
================================================================================
This dataset comprises 86 articles systematically reviewed to evaluate the 
application of artificial intelligence (AI) and machine learning (ML) techniques 
in the diagnosis and prognosis of Interstitial Lung Diseases (ILDs), with a 
particular focus on Idiopathic Pulmonary Fibrosis (IPF). The dataset includes 
comprehensive information on study characteristics, methodological approaches, 
performance metrics, risk-of-bias assessments, and validation strategies.


COLUMN DESCRIPTIONS
================================================================================

1. ARTICLE IDENTIFIERS
--------------------------------------------------------------------------------
Label                Unique identifier assigned to each article in the 
                     systematic review
                     Allowed Values: Article1 through Article86

First_Author         First author's surname of the cited article
                     Allowed Values: Text (author name)

Title                Full title of the published article
                     Allowed Values: Free text

Journal              Name of the journal where the article was published
                     Allowed Values: Journal name (abbreviated in analysis)

Year                 Publication year
                     Allowed Values: Integer (2016-2026)

Country              Country where the study was conducted
                     Allowed Values: Country name (e.g., USA, South Korea, 
                     China, Italy)


2. STUDY FOCUS AND PATIENT POPULATION
--------------------------------------------------------------------------------
ILD_only             Study focused exclusively on ILD patients
                     Allowed Values: Yes / No

IPF_only             Study focused exclusively on IPF patients
                     Allowed Values: Yes / No

NSIP_only            Study focused exclusively on NSIP patients
                     Allowed Values: Yes / No

HP_only              Study focused exclusively on HP patients
                     Allowed Values: Yes / No

Mixed_focus          Study included mixed patient populations (multiple ILD 
                     subtypes)
                     Allowed Values: Yes / No

Mean_Average_Age     Mean or average age of the study population
                     Allowed Values: Numeric value (years) or Not Found

Num_Patients_Gender_Male_Female
                     Number of patients with gender distribution
                     Format: Male; Female
                     Allowed Values: e.g., "45; 32" or Not Found

Sample_Size          Total number of patients included in the study
                     Allowed Values: Numeric value or Not Found

Size_of_Training_Group
                     Number of patients used for model training
                     Allowed Values: Numeric value or Not Found

Size_of_Test_Validation_Group
                     Number of patients used for testing/validation
                     Allowed Values: Numeric value or Not Found


3. RESEARCH DESIGN AND APPROACH
--------------------------------------------------------------------------------
Research_Associated_Area
                     Primary research domain based on data modality
                     Allowed Values: Hybrid / Radiomics / Genomics / Proteomics 
                     / Histology Microscope

Type_of_Approach     Methodological approach category
                     Allowed Values: Machine Learning / Deep Learning / Hybrid

Algorithms_Used      Specific algorithms employed in the study
                     Allowed Values: Free text (e.g., CNN, LASSO, XGBoost, 
                     Random Forest)

Prognostic           Study evaluated prognostic outcomes
                     Allowed Values: Yes / No

Diagnostic           Study evaluated diagnostic performance
                     Allowed Values: Yes / No

Exams                Type(s) of examinations used for data acquisition
                     Allowed Values: CT / FVC / Blood/DNA / Blood / Radiography 
                     / Hybrid / DLCO / Histology image / CT+Radiomics / 
                     CT+Genomics

Software_used        Software tools or platforms utilized in the study
                     Allowed Values: Free text or Not Reported


4. PERFORMANCE METRICS
--------------------------------------------------------------------------------
NOTE: All performance metric columns accept numeric values within the range 
0 to 1 or Not Found when not reported.

AUC                  Area Under the Receiver Operating Characteristic Curve
                     Allowed Values: [0, 1] or Not Found

C_Index              Concordance Index (for prognostic models)
                     Allowed Values: [0, 1] or Not Found

IQR                  Interquartile Range
                     Allowed Values: [0, 1] or Not Found

Brier_Score          Brier Score (calibration metric)
                     Allowed Values: [0, 1] or Not Found

p_values             Statistical significance values
                     Allowed Values: [0, 1] or Not Found

PPV                  Positive Predictive Value
                     Allowed Values: [0, 1] or Not Found

NPV                  Negative Predictive Value
                     Allowed Values: [0, 1] or Not Found

Sensitivity          True positive rate / Recall
                     Allowed Values: [0, 1] or Not Found

Accuracy             Proportion of correct predictions
                     Allowed Values: [0, 1] or Not Found

Specificity          True negative rate
                     Allowed Values: [0, 1] or Not Found

F1Score              Harmonic mean of precision and recall
                     Allowed Values: [0, 1] or Not Found


5. STUDY SPECIFICS
--------------------------------------------------------------------------------
Confusion_Matrix     Whether a confusion matrix was reported
                     Allowed Values: Yes / Not Found

FVC_analysis         Whether Forced Vital Capacity analysis was performed
                     Allowed Values: Yes / Not Found

reported_threshold_probability_cutoff
                     Whether a probability threshold/cutoff was reported
                     Allowed Values: Yes / Not Found

comparison_with_human_experts_if_reported
                     Details of comparison with human experts
                     Allowed Values: Not Found or description (e.g., "Yes (2 
                     experts)", "Yes (3 radiologists)")


6. DIAGNOSTIC AND PROGNOSTIC TARGETS
--------------------------------------------------------------------------------
DIAGNOSTIC_target_UIPvsnon_UIP_IPFvsNSIP_IPFvsHP_ILDvsnormal
                     Diagnostic classification tasks
                     Format: Task1; Task2; Task3
                     Allowed Values: e.g., "UIP vs non-UIP; IPF vs NSIP; ILD vs 
                     normal" or Not Found

PROGNOSTIC_all_cause_mortality_1y_2y_3y_4y_5y_FVC_decline_acute_exacerbation
                     Prognostic prediction tasks
                     Format: Outcome1; Outcome2
                     Allowed Values: e.g., "1-year mortality; FVC decline" or 
                     Not Found


7. REFERENCE STANDARDS
--------------------------------------------------------------------------------
Reference_Standard_MDD_surgical_lung_biopsy_expert_consensus_clinical_follow_up_DIAG_death_registry_medical_record_review_telephone_follow_up
                     Reference standard(s) used for diagnosis or outcome 
                     verification
                     Format: Method1; Method2
                     Allowed Values: e.g., "MDD; surgical lung biopsy; expert 
                     consensus" or Not Found


8. SEGMENTATION AND VALIDATION
--------------------------------------------------------------------------------
Segmentation_Method_manual_semiautomatic_automatic_none_deep_Learning
                     Method used for region of interest segmentation
                     Allowed Values: manual / semiautomatic / automatic / none 
                     / deep learning / Not Found

Validation_method_internal_cross_validation_k_fold_specification_train_validation_test_split_with_percentages_external_validation_on_different_center_different_scanner_temporal_validation_novalidation
                     Validation strategy employed
                     Format: Method; details
                     Allowed Values: e.g., "10-fold cross-validation; 80/20 
                     train/test split" or Not Found


9. QUALITY ASSESSMENT (RISK OF BIAS)
--------------------------------------------------------------------------------
QUADAS-AI DOMAINS (for diagnostic studies):

QUADASIA_patient_selection
                     Risk of bias in patient selection domain
                     Allowed Values: 0 (low risk / yes) / 1 (high risk / no or 
                     unclear)

QUADASIA_index_test
                     Risk of bias in index test domain
                     Allowed Values: 0 (low risk / yes) / 1 (high risk / no or 
                     unclear)

QUADASIA_reference_standard
                     Risk of bias in reference standard domain
                     Allowed Values: 0 (low risk / yes) / 1 (high risk / no or 
                     unclear)

QUADASIA_flow_and_timing
                     Risk of bias in flow and timing domain
                     Allowed Values: 0 (low risk / yes) / 1 (high risk / no or 
                     unclear)

PROBAST DOMAINS (for prognostic studies):

PROBAST_participants
                     Risk of bias in participants domain
                     Allowed Values: 0 (low risk / yes) / 1 (high risk / no or 
                     unclear)

PROBAST_preedictors
                     Risk of bias in predictors domain
                     Allowed Values: 0 (low risk / yes) / 1 (high risk / no or 
                     unclear)

PROBAST_outcome
                     Risk of bias in outcome domain
                     Allowed Values: 0 (low risk / yes) / 1 (high risk / no or 
                     unclear)

PROBAST_analysis
                     Risk of bias in analysis domain
                     Allowed Values: 0 (low risk / yes) / 1 (high risk / no or 
                     unclear)

SCORING INTERPRETATION FOR QUADAS-AI AND PROBAST:
--------------------------------------------------------------------------------
0 = Yes (low risk of bias) - the signaling question was adequately addressed, 
    indicating low concern for bias

1 = No or Unclear (high risk of bias) - the signaling question was not 
    adequately addressed or insufficient information was provided, indicating 
    high concern for bias


SUMMARY OF VALUE TYPES BY COLUMN
================================================================================
Value Type          Columns
--------------------------------------------------------------------------------
Text (Free)         Label, First_Author, Title, Journal, Country, 
                    Algorithms_Used, Software_used

Integer             Year, Sample_Size, Size_of_Training_Group, 
                    Size_of_Test_Validation_Group

Numeric (Age)       Mean_Average_Age

Numeric [0,1]       AUC, C_Index, IQR, Brier_Score, p_values, PPV, NPV, 
                    Sensitivity, Accuracy, Specificity, F1Score

Binary (Yes/No)     ILD_only, IPF_only, NSIP_only, HP_only, Mixed_focus, 
                    Prognostic, Diagnostic, Confusion_Matrix, FVC_analysis, 
                    reported_threshold_probability_cutoff

Categorical         Type_of_Approach, Research_Associated_Area, Exams, 
                    Segmentation_Method_manual_semiautomatic_automatic_none_
                    deep_Learning

Binary (0/1)        All QUADAS-AI and PROBAST domains

Special             Num_Patients_Gender_Male_Female (format: Male; Female)
                    diagnostic/prognostic targets (format: Task1; Task2)
                    reference standard (format: Method1; Method2)

Not Found           All columns except labels may contain Not Found when 
                    information is unavailable


NOTES ON DATA COLLECTION
================================================================================
1. Not Found is used when the information was not reported in the original 
   article

2. For multi-label columns (e.g., diagnostic targets, reference standards), 
   multiple values are separated by semicolons (;)

3. QUADAS-AI was applied to diagnostic studies; PROBAST was applied to 
   prognostic studies

4. Values 0 and 1 in QUADAS-AI/PROBAST domains follow the standard signaling 
   question interpretation:
   - 0 = Yes (low risk of bias)
   - 1 = No or Unclear (high risk of bias)


CONTACT AND CITATION
================================================================================
For questions regarding this dataset, please refer to the corresponding author 
of the systematic review.

Last updated: August 2026
================================================================================
