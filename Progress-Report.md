# Progress Report
- Link to main Gooogle Colab: https://colab.research.google.com/github/WilliamJWen/Project42/blob/main/colab_notebooks/model.ipynb
- Link to Resnet Transfer Learning Playground: https://colab.research.google.com/drive/1BltcwRo7RDkh5L4sehQEtoJ3TNJcX_WV

### Completed And Ongoing Tasks
| **Assigned Task**                       | **Internal Deadline** | **Hard Deadline** | **Assignee(s)** | Status |
|-----------------------------------------|-----------------------|-------------------|-----------------|--------|
| Split Data for both two step training process | 03-01 | 03-07 | William | ✅ |  
| Debugging for baseline model | 03-02 | 03-04 | William | ✅ |
| Research existing models trained for similar purposes that could be applied for Transfer Learning | 03-02 | 03-06 | Paul  |Ongoing| 
| Research models applicable of Transfer Learning utilizing tutorials and lab| 03-02 | 03-06 | Vedansh  |Ongoing|  
| Research on Convolutional Auto-encoder Architecture | 03-02 | 03-07 | William | ✅ |    
| Write Individual Contributions and Responsibilities of Progress Proposal | 03-04 | 03-06 | Paul | Ongoing |
| Write Data Processing Part of Progress Proposal | 03-04 | 03-06 | William | Not Started |
| Build, train, and test baseline model | 03-05 | 03-07 | Nathan | ✅ |     
| Build, train, and test step 1 of primary model | 03-06 | 03-07 | Nathan | ✅ |  
| Build alternate transfer learning model | 03-06 | 03-07 | Vedansh | Ongoing |     
| Debugging for primary model | 03-06 | 03-07 | William | Ongoing |
| Write Baseline Model and Primary Model of Progress Proposal | 03-06 | 03-07 | Nathan | Ongoing |
| Research on Visualization Software| 03-06 | 03-07 | William |Not Started| Not Started |
| Split Data for both two step training process | 03-06 | 03-07 | Paul | Not Started |
| Split Data for both two step training process | 03-06 | 03-07 | Paul | Not Started|
| Data processing: Research on compression defects removal | N/A | 03-07 | William| Ongoing |
| Write Introduction and Alternate Model Description for Transfer Learning | 03-06 | 03-07 | Vedansh | Ongoing |
| Dummy Task Holder Dummy task holder  | 02-02 | 02-06 | William | Incomplete |
| Dummy Task Holder Dummy task holder  | N/A | 02-06 | All Members | Ongoing |
| Dummy Task Holder Dummy task holder | N/A | 02-06 | All Members | Ongoing |
| Dummy Task Holder Dummy task holder | N/A | 02-06 | All Members | Ongoing |
| Dummy Task Holder Dummy task holder | N/A | 02-06 | All Members | Ongoing |
| Dummy Task Holder Dummy task holder | N/A | 02-06 | All Members | Ongoing |

**Nathan Tasks**
* Project Proposal
  * Research on Background & Related Work
  * Wrote Background & Related Work section
  * Researched and found data sources listed in proposal
  * Proposed architecture inspired by ZED
  * Designed and wrote Baseline Model section
  * Wrote Project Plan section
  * Revised and formatted document
* Project
  * Wrote, trained, tested baseline model
  * Wrote, trained, tested step 1 of primary model (autoencoder)
  * Will write baseline model and primary model sections

### Future Tasks You'd like to take on
| **Task Division**                       | **Internal Deadline** | **Hard Deadline** | **Assignee(s)** | Status |
|-----------------------------------------|-----------------------|-------------------|-----------------|--------|
| Dummy Task Holder Dummy task holder | N/A | 02-06 | All Members | Ongoing |
| Dummy Task Holder Dummy task holder | N/A | 02-06 | All Members | Ongoing |
| Dummy Task Holder Dummy task holder | N/A | 02-06 | All Members | Ongoing |
| Dummy Task Holder Dummy task holder | N/A | 02-06 | All Members | Ongoing |


### List of Thoughts from William
- Remove normalization step from data preprocessing. Intuition: now the difference between images is small. Using the original 0-255 maybe could magnify the difference.
- Three step: 1) RestNet: get embedding (2) Decoder to regenerate image (3) Classifier based on pixel-wise difference
- Use raw AI-generated images / single source like Midjourney
### Research