# Implementing Increased Transparency and Reproducibility in Economics: Lessons Learned from the American Economic Association

## Abstract

Replicability is at the core of the scientific enterprise, yet recurring concerns about the extent of replicability in various disciplines, including economics, have emerged over the past three decades. This article examines the current state of transparency and reproducibility in economics, drawing from systematic efforts to enhance these aspects at the American Economic Association (AEA). We analyze the replication continuum—from computational reproducibility to generalizability—and document the evolution of data availability policies and replication archives. Through empirical evidence from verification procedures implemented at AEA journals, we demonstrate that modern publications have substantial room for improvement in terms of transparency and completeness. Our findings reveal that while 85% of papers with available data can achieve partial reproducibility, significant challenges remain in data curation, citation practices, and computational reproducibility. We present concrete measures that have been implemented to address these challenges and discuss their preliminary outcomes, concluding with observations on integrating reproducibility into the scientific workflow in social sciences.

## Keywords

Reproducibility, Replicability, Data Availability, Scientific Transparency, Economics Publishing, Research Methodology

## 1. Introduction

![Title Slide](pptx_images/image1.png)

The scholarly discourse has fundamentally evolved since the 18th century, when publications contained more or less everything needed to support their arguments. Early publications, particularly those dealing with empirical data, included complete data tables and relatively simple mathematical methods that were fully documented within the publication itself (Vilhuber, 2020). 

![Historical Example](pptx_images/image4.jpg)

This completeness is exemplified by the very first issue of the American Economic Review in 1911, which featured a study on seasonal variations in the New York money market. The data was provided as a large fold-out table that exceeded the size of any single page but was essential for readers to understand and verify the analysis. The publication format was adapted to accommodate this transparency requirement.

As data became electronic and mathematical methods were transcribed to code, some essential elements of publications began to disappear from the publication record. This occurred partly because these elements were difficult to access, store, and preserve. The transition was particularly challenging in the 1960s and 1970s when computer code was implemented on cards in a definitively transitory way, making it very difficult to cite or provide to others.

## 2. The Replication Continuum: Definitions and Framework

![Replication Continuum](pptx_images/image5.png)

To address confusion in terminology, we adopt a standardized framework for the replication continuum that has emerged from various reports and scholarly discussions:

### 2.1 Computational Reproducibility

**Reproducibility** (often called computational reproducibility) occurs when researchers use the same data, same code, same methods, and same context to verify that what appears in a published paper is actually produced by the provided materials. This can be thought of as an audit study and has been called by various terms in the economics literature, including narrow replication, pure replication, and verification.

### 2.2 Replicability

**Replicability** involves implementing analysis with different code, different aspects of the methodology, different models, or different software. Researchers might also conduct new data collection that mimics the original data collection but uses fundamentally the same methods and context. Much of this type of work occurs within the same paper through robustness tests requested by referees.

### 2.3 Generalizability

**Generalizability** goes beyond any single paper, occurring when researchers apply methods to very different backgrounds, using different data, different methods, and different contexts or countries.

## 3. Progress and Persistent Challenges

### 3.1 Historical Progress

![Timeline of Developments](pptx_images/image6.png)

Significant progress has been made toward improving transparency and reproducibility over the past several decades:

**Replication Archives and Data Availability Policies**: These initiatives began emerging in the mid-1980s and expanded substantially in the early 2000s. The Journal of Applied Econometrics established the oldest replication archive in 1985, with most economics journals eventually coalescing around relatively common standards for data availability policies.

**Shared Open-Source Software**: Stata packages, R packages, and other shared analytical tools became prevalent in the early 2000s, facilitating discussion about analytical methods by providing common platforms for conducting and sharing analyses.

**Better Public Use and Shared Data**: The emergence of easily downloadable public data repositories (ICPSR, IPUMS) and restricted access data through research data networks occurred primarily in the 2000s, vastly expanding joint access to data underlying research while maintaining appropriate confidentiality restrictions.

**Improved Access to Preprints**: Enhanced mechanisms for sharing publications prior to peer review and formal publication, including working papers and preprint archives, expanded greatly in the early 2000s in economics, physics, and mathematics.

### 3.2 The Reproducibility Crisis

![Reproducibility Statistics](pptx_images/image7.png)

Despite these advances, evidence suggests substantial reproducibility challenges remain. Statistical analyses of reproducibility across various testing initiatives consistently show success rates gravitating around 20-30% for complete reproducibility.

Recent systematic evaluation of replication archives from American Economic Association journals reveals more nuanced results:
- When data is available and researchers succeed in reproducing at least half of the tables and figures, classification as "reproducible" reaches approximately 85%
- However, a large fraction of economics research uses restricted access data, raising questions about the accessibility of verification materials

This presents a "glass half-full or half-empty" situation that generates significant discussion within the open access community, with some viewing 85% partial reproducibility as insufficient for scientific standards.

## 4. Systematic Challenges in Current Practices

### 4.1 Data Curation Problems

![Data Citation Issues](pptx_images/image8.png)

**Inadequate Citations**: Despite the existence of data citation standards for over a decade, proper data citations remain largely absent from manuscripts. Researchers often provide insufficient information to locate the exact data used in their analysis.

**Impermanent Locations**: Many data providers fail to offer permanent locations for their datasets, making long-term reproducibility challenging even when initial citations are adequate.

**Unclear Provenance**: When data cannot be shared due to confidentiality or other restrictions, researchers often fail to provide systematic information about data sources, access procedures, and usage rights.

### 4.2 Repository and Archive Challenges

![Repository Reliability](pptx_images/image9.png)

Not all repositories are created equal in terms of reliability and permanence:

**Commercial Platforms**: Services like Dropbox, Google Drive, and similar platforms lack permanence guarantees and can be deleted at any time by users or discontinued by companies.

**Institutional Repositories**: Even well-intentioned institutional repositories may lack long-term funding assurance or may be located in institutions facing various challenges.

**Restricted Access Repositories**: Questions remain about long-term preservation commitments for restricted access data, particularly from private institutions, school districts, and research institutes.

## 5. American Economic Association Implementation

### 5.1 Policy Framework

![AEA Policy](pptx_images/image10.png)

The American Economic Association has implemented comprehensive policies across its eight journals to address reproducibility challenges:

**Enhanced Enforcement**: Moving beyond simple policy statements to active verification of materials prior to publication acceptance.

**Standardized Requirements**: Implementing consistent standards for documentation, accessibility, and testing across all AEA publications.

**Infrastructure Investment**: Partnering with openICPSR to create a dedicated repository for AEA publications with rich metadata and permanent access.

### 5.2 Verification Procedures

![Verification Process](pptx_images/image11.png)

The AEA has implemented systematic reproducibility checks conducted by trained undergraduate researchers:

**Scope of Review**: Every submitted paper undergoes evaluation for:
- Provenance documentation and data citations
- Quality of README documentation
- Code clarity and organization
- Reproducibility of analysis

**Training Program**: Approximately 50 undergraduates have been trained to conduct these verifications, with ongoing training of additional staff to handle increasing submission volumes.

**Success Metrics**: As of the reporting period, over 600 assessments have been completed, with manuscripts typically requiring multiple cycles for full compliance.

### 5.3 Repository Infrastructure

![Repository Features](pptx_images/image12.png)

The AEA Data and Code Repository provides:
- Rich metadata for all deposits
- Full viewable listings of all files within deposits
- Individual and complete deposit download capabilities
- Proper citation generation for deposits
- Integration with existing DOI and academic infrastructure
- Searchability through Google Scholar and Google Dataset Search

## 6. Empirical Findings and Outcomes

### 6.1 Software Usage Patterns

![Software Distribution](pptx_images/image13.png)

Analysis of AEA submissions reveals:
- 72% of all articles use Stata
- 22% use MATLAB
- Small percentage use open source alternatives

This concentration facilitates training and support but highlights the field's dependence on proprietary software.

### 6.2 Data Access Challenges

Approximately 40% of submitted research uses data that is not directly accessible for verification, requiring alternative approaches:

**Partnership Solutions**: Collaboration with institutions that have data access to conduct verification on behalf of the AEA.

**Tiered Verification**: Development of procedures for papers using confidential data that cannot be directly accessed.

### 6.3 Common Implementation Problems

**Manual Processes**: Many submissions include manual manipulations that could be automated, creating barriers to reproducibility.

**Package Management**: Researchers often fail to document software package versions and dependencies, leading to incompatibility issues.

**Inadequate Documentation**: README files frequently lack sufficient detail for successful replication by independent researchers.

## 7. Best Practices and Recommendations

### 7.1 For Authors

![Author Guidelines](pptx_images/image14.png)

**Robust Coding Practices**:
- Automate all analysis steps rather than implementing manual changes
- Use master scripts to control entire analytical workflows
- Avoid manual copying of results between analytical stages
- Write out tables and figures programmatically

**Documentation Requirements**:
- Provide clear, linear instructions rather than lengthy prose descriptions
- Include proper data citations with complete provenance information
- Document software package versions and dependencies
- Create scripts to install all necessary prerequisites

**Data Management**:
- Provide data availability statements explaining access procedures
- Clarify usage rights and redistribution permissions
- Citation of data packages and their creators when required

### 7.2 For Institutions

**Training Programs**: Integration of reproducibility practices into curricula and professional development programs.

**Infrastructure Support**: Provision of tools to streamline reproducibility processes, including DOI assignment for research deposits and integrated citation mechanisms.

**Verification Services**: Consideration of internal verification services to assess reputational costs and benefits of transparent research practices.

### 7.3 For Journals

**Standardized Practices**: Implementation of transportable methods and tools that can be shared across publications rather than custom solutions.

**Enhanced Enforcement**: Movement from policy statements to active verification and support for authors.

**Community Resources**: Development of shared guidance and training materials that benefit the entire research community.

## 8. Remaining Challenges and Future Directions

### 8.1 Scalability Concerns

![Scaling Issues](pptx_images/image15.png)

The most significant challenge facing widespread implementation of reproducibility verification is resource requirements. Current AEA implementation requires substantial staff time and expertise, raising questions about scalability to other journals and publishers.

### 8.2 Restricted Data Tensions

The tension between data access restrictions and reproducibility requirements will likely intensify, particularly as federal regulations potentially expand requirements for data sharing in policy-relevant research.

### 8.3 Technological Evolution

**Computational Intensity**: Some modern research requires substantial computational resources (supercomputing clusters, extended processing time) that challenge traditional reproducibility verification approaches.

**Software Evolution**: Rapid changes in software environments and package ecosystems create ongoing challenges for long-term reproducibility.

## 9. Implications for the Scientific Enterprise

### 9.1 Credibility and Trust

![Credibility Framework](pptx_images/image16.png)

The credibility of research claims fundamentally depends on the transparency of every component, from source data through analytical methods to final results. This credibility becomes particularly crucial when research informs policy decisions or addresses questions with significant social implications.

### 9.2 Educational Transformation

Implementation of reproducibility standards will necessitate changes in how research is taught and conducted:
- Integration of reproducibility practices into graduate and undergraduate curricula
- Development of new professional skills related to data management and code organization
- Evolution of institutional support structures for reproducible research

### 9.3 Research Infrastructure Evolution

The solutions to current reproducibility challenges will transform research infrastructure requirements:
- Enhanced data repository systems with long-term preservation guarantees
- Improved software and computational environment management
- New models for verification and validation in scientific publishing

## 10. Conclusion

The implementation of increased transparency and reproducibility in economics represents both a return to historical scientific values and an adaptation to modern research practices. While significant challenges remain, the systematic approach implemented at the American Economic Association demonstrates that meaningful progress is achievable through coordinated policy changes, infrastructure investment, and community commitment.

The evidence suggests that modern publications can reacquire the transparency and completeness that characterized earlier scientific discourse, but this requires sustained effort across multiple dimensions: author practices, institutional support, journal policies, and technological infrastructure. Success in this endeavor will ultimately enhance the credibility and impact of economic research while providing a model for broader scientific disciplines facing similar challenges.

![Conclusion](pptx_images/image17.png)

The path forward requires continued collaboration among authors, institutions, journals, and the broader scientific community to develop and implement standards that balance accessibility with practicality, transparency with efficiency, and innovation with reproducibility. As these practices become more widespread and systematic, they will likely become integral to how research is conceived, conducted, and communicated in the social sciences.

## References

- Vilhuber, L. (2020). Implementing Increased Transparency and Reproducibility in Economics: Lessons Learned. Presentation materials and transcript available at: https://doi.org/10.5281/zenodo.3735536

## Data and Code Availability Statement

The materials underlying this article, including the original presentation slides, transcript, and extracted images, are available in the repository at: https://github.com/vilhuber/replicability-presentation-2020. The presentation materials are licensed under CC BY-NC 4.0.

---

*Corresponding Author: Lars Vilhuber, Cornell University*
*The opinions expressed in this article are solely the author's and do not represent the views of the U.S. Census Bureau, the American Economic Association, or any funding agencies.*