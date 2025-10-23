# Overview
This week we examined methodologies for performing a digital forensic investigations. In different sectors of the industry, there are very specific techniques for digital forensics; however, it is important to also understand the general framework for approaching an effective forensic investigation. A forensic methodology is not a step-by-step set of instructions but, rather, a high-level plan for how you would expect a forensic investigation should happen. And, while technical tasks are usually included in any good methodological approach, a good process model often also includes steps detailing planning and preparation, wrap-up and reporting, and any policies or other requirements you feel are necessary to successfully handle an investigation. By the end of this course, you will draft a digital forensic methodology based on a corporate espionage investigation that will be provided to you.

# Lecture Videos
1. [Methodologies](https://www.youtube.com/watch?v=8GVybARqFIM&list=PLOyoN66N_b2XRE63Y20XM5NpC9coc9NEQ&index=1)
2. [Rules of Evidence](https://www.youtube.com/watch?v=zL5HW8IkwNs&list=PLOyoN66N_b2XRE63Y20XM5NpC9coc9NEQ&index=2) 
3. [Technical Information](https://www.youtube.com/watch?v=rvM51wDKGak&list=PLOyoN66N_b2XRE63Y20XM5NpC9coc9NEQ&index=3)
4. [Common Frameworks](https://www.youtube.com/watch?v=vIjZywNNZ-8&list=PLOyoN66N_b2XRE63Y20XM5NpC9coc9NEQ&index=4)

# Terminology

### Digital Forensics
The retrieval, analysis, and use of digital evidence in a civil or criminal investigation.

### Original Data
The source of the forensic image. The goal is to touch the original data as little as possible.

### Forensic Image
A forensics image is an image containing the bit-level data. This is an exact, sector-by-sector copy of a digital storage device to preserve all data, including active, deleted, and unallocated files, for later analysis


### Locard's Exchange Principle
Locard's exchange principle is a foundational concept in forensic science that states that whenever two objects come into contact, there is a mutual exchange of material. This principle can be summarized as, "Every contact leaves a trace".

### Digital Evidence
Information stored or transmitted in binary form that can be used in a court of law

### Rules of Evidence
Legal principles that govern what information can be presented in court, including forensic evidence like DNA or ballistics. These rules determine if evidence is admissible, ensuring it is relevant, reliable, and trustworthy to help a fact-finder decide a case, not based on bias or misinformation.

### Chain of Custody
The chronological documentation that records the sequence of who handled evidence from the moment it was collected to its presentation in court. This unbroken trail is crucial for proving the evidence's integrity and ensuring it has not been tampered with, substituted, or contaminated.

### Daubert Standard
The Daubert standard is the legal framework used by judges in U.S. federal courts to assess the reliability and relevance of scientific, technical, or specialized expert witness testimony, including forensic evidence. The standard emerged from the 1993 Supreme Court case Daubert v. Merrell Dow Pharmaceuticals, which established the judge as a "gatekeeper" responsible for determining the admissibility of such evidence. 

### Order of Volatility
The order of volatility is a forensic principle for collecting data from a system, starting with the most volatile information and moving to the least volatile, to ensure critical evidence isn't lost. 

### Inculpatory Evidence
Evidence to establish guilt or blame.

### Exculpatory Evidence
Evidence to establish innocence.

### Evidence Tampering
Concealment, destruction, alteration, or falsification of evidence. Crime in many states. See the Mattel v. MGA Entertainment, Inc. case.

# Tools
* FTK Imager
* Encase
* DCFLDD
* Autopsy
* X-Ways

# Concepts
* Aim to touch as little original data as possible. If using original data, there is greater chance that you could somehow alter the data making it essentially unusable for your forensic investigation. Instead, you should always work from copies of data.

* First step in any investigation: Always take two completed copies (a.k.a. bit-level copies) of the data; one to work from, and one that you can restore from if needed.
>>* You can do this with many of the industry standard tools such as Encase, FTK Imager, or basic Linux tools like DCFLDD

* A forensic examiner may be called upon to testify that an item is what it is claimed to be. In order to be able to authenticate data and process, it's important that we understand the why behind the what with automatic tools like FTK Imager.

* General order of volatility is:
>> 1. Registers and cache
>> 2. Routing tables
>> 3. ARP cache
>> 4. Process table
>> 5. Kernel statistics and modules
>> 6. Main memory
>> 7. Temporary file systems
>> 8. Secondary memory
>> 9. Router configuration
>> 10. Network topology
>>>>>>[[https://o.quizlet.com/2xhX4w9sbuERDeL1ySleNw_b.png|alt=Volatility by Data Type]]

* It is important that we shouldn't exceed our knowledge. Don't take on an investigation that exceeds your skills or specializations in digital forensics. This is an issue in other fields too, such as IT. 
>>* Referring to a specialist is okay. Think of the healthcare industry.
>>* In the field of forensics, if you overextend your knowledge, it affects your reputation which is one of the most important things as a forensic examiner. You don't want your lack of knowledge to come out in court, for example.

* Create an analysis plan is also very important. Before you begin ANY forensic investigation, you should have a defined plan for analysis. For example, how will you gather the evidence, is there concern about evidence tampering, what tools will you use? etc. 

* Three main technical data considerations: lifespan of information, collecting information quickly, and collecting bit-level information. 
>>* How long is the information valid? Refer to the order of volatility- data types have different life spans. For example, network information may only exist for the time in which the data is passing through a router. That may only be milliseconds.
>>* Collection should be as quickly as possible to avoid issues with volatility. Sometimes data retention is based on a companies policies or requirements set by the company of the state or even federal government.
>>* Data collection should be at the bit-level (think 1's and 0's). As investigators, we have to see if bit-level data has been hidden. We need to use tools that allow evaluation and manipulation of bit-level data. This might look like reconstructing fragments of a file in order to find a deleted file. We don't want to depend on the operating systems representation of the data, we should depend on the bit-level data.

* If two tools are able to yield the same results, it's a powerful indication that the evidence is accurate. It would be difficult for the opposing council to find issue with your examination.

* We have to document our forensic methodology and findings. This helps to professionally present your findings. Need to be able to replicate the method and be able to follow it for multiple types of investigations. Without the documentation, courts are unlikely to accept results.

* The word "forensics" means suitable for a court of law. Evidence used in an investigation needs to be retrieved, handled, and analyzed in a forensically sound manner. Hayes, D. R. (n.d.)

* Forensically sound means that there cannot be any chance of tampering. The evidence needs to remain in its original state and the chain of custody must be documented.

* Myth: Computer Security and Computer Forensics are the same.
>>>* Computer security is proactive (before an incident or crime)
>>>* Digital forensics is reactive (after an incident or a crime has occurred)

* Myth: Computer Forensics is about Investigating Computer Crime
>>>* Computer forensics is not only about solving computer crime. It is equally important in other cases, such as murder, embezzlement, and corporate espionage. 
>>>* [Example](https://www.ojp.gov/ncjrs/virtual-library/abstracts/mass-shootings-virginia-tech-april-16-2007-report-review-panel)

* E-mail is very important for digital investigations. It can provides evidence of control, ownership, and intent.
>>>* E-mail is often used to prove guilt through controls ownership and intent in child pornography or murder cases.
>>>* MD5 hashing can be used to verify that an image from one computer is the same as an image file found on another computer.
>>>* E-mail can also be used to help reconstruct the chain of events that let up to a crime because of the dates and times on email chains.
>>>* E-mail can also provide the endurance of evidence. Because email is stored in the recipients email, on the email servers during transit, and the source email, simple deletion of data doesn't always get rid of the evidence.
>>>* E-mail also provides admissibility as judges often accept this as a form of evidence. See Rombom et al. v. Weberman et al.
>>>* Stored Communications Act (SCA) protects emails. Disagreement between big companies like the government and email provides like Google and Yahoo.

* Images are important to digital investigations. They contain metadata that can often help with a case. Metadata can include camera type, GPS location, etc.
>>>* Most common forms of photos are .bmp, .jpg, .tiff, and .png.
>>>* Online platforms often strip metadata before uploading. This means getting the data may require a subpoena. 

* Debate between you should pull the plug on a computer you are forensically investigating is still ongoing. Most people believe you should not because websites visited and internet search history is temporarily stored in RAM. 

* Mobile forensics has become increasingly important. Cell phones are used to track down suspects. You can see who they know (contacts), appointments (calendar), who they have been speaking to (call logs), and what the person has been saying (text messages, email, social media, etc.)

* Skills needed for forensic investigation:
>>>* Computer science
>>>* Legal expertise
>>>* Communication
>>>* Linguistic abilities
>>>* Continuous learning
>>>* Programming
>>>* An appreciation for confidentiality

# Additional Resources

* [Federal rules of evidence](https://www.law.cornell.edu/rules/fre)

* [DC3 standards](https://www.dc3.mil/Missions/Cyber-Forensics-Laboratory/)

* [The DFRWS Framework](https://dfrws.org/wp-content/uploads/2019/06/2004_USA_pres-a_framework_for_digital_forensic_science.pdf)

* [An Event-Based Digital Forensics Investigation Framework](https://www.cerias.purdue.edu/assets/pdf/bibtex_archive/2004-53.pdf)

# Sources
* Hayes, D. R. (n.d.). A Practical Guide to Digital Forensics Investigations, 2nd Edition. Retrieved from https://platform.virdocs.com/read/1662464/14/#/4/2/2[ch01],/3:0,/3:0