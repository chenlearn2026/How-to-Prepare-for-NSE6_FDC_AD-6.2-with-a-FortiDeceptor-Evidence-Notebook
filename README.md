# How-to-Prepare-for-NSE6_FDC_AD-6.2-with-a-FortiDeceptor-Evidence-Notebook
A handover arrives with two attachments: a map of where the team placed its decoys and a diagram of activity observed overnight. 
Which one would you open to establish what was deployed? Which one would you open to reconstruct what happened? That distinction is a good organizing principle for the FortiDeceptor 6.2 Administrator exam.

Use the CertQueen [NSE6_FDC_AD-6.2 exam questions](https://www.certqueen.com/NSE6_FDC_AD-6.2.html) in this guide to practice that distinction on paper before opening a product lab.

## Build two pages for the same environment

On the first page, draw the intended deployment. Label the management boundary, deployment networks, decoys and services. On the second, record a fictional observation with a time, source, destination and service. Only the second page contains evidence of an interaction. Keeping the pages separate makes a useful habit of asking whether you are reading a configuration claim or an operational observation.

The Fortinet NSE 6 - FortiDeceptor 6.2 Administrator exam gives candidates 60 minutes for 30–40 questions in English. Deployment and system configuration accounts for 35–45% of the exam; deception accounts for 55–65%. The two scenarios below are original practice questions based on the published objectives.

## Original practice scenario

A change reviewer needs evidence of decoy placement. An incident reviewer needs to examine relationships among observed interactions. Which pairing fits those requests?

- A. Attack map for both reviews
- B. Deployment map for placement, attack map for observed activity
- C. Administrator list for placement, deployment map for activity
- D. MITRE ICS matrix for both reviews

**Answer B.** The deployment map addresses where the design places assets. The attack map helps interpret observed activity. A classification matrix can enrich an investigation, but it cannot establish where your team placed a particular decoy.

## Use a missed answer to design the next lab

Suppose you chose the deployment map for both reviewers. Writing “wrong map” in your notes will not help much next week. Instead, write two sentences that begin with different verbs: the team intended to place a decoy in this segment; the team observed activity involving this asset. Now name the source you would consult for each sentence. The distinction matters whenever several product views contain the same asset name.

## A second decision to test

A candidate has ten study sessions. Which plan best reflects the published blueprint while keeping time for both domains?

- A. Spend all ten sessions on decoy VMs
- B. Divide the sessions equally among individual product screens
- C. Start with roughly four sessions on deployment and configuration and six on deception, then adjust after practice
- D. Reserve six sessions for configuration because it appears first

**Answer C.** Four and six are a reasonable study allocation within the published ranges. They are not a prediction of the exact question count. Adjust the next session to the weaknesses revealed by your review.

## Turn each lab into a decision record

| Decision | Evidence to keep | Useful follow-up |
|---|---|---|
| Select a management model | Boundary diagram | What communication is permitted? |
| Choose a decoy service | Description of the segment | Why does the service belong there? |
| Relate incidents | Asset identities and timestamps | What other explanation fits the record? |

Take the exercise one step further by removing the timestamp from the observation. What can you still say confidently? You may still know which asset is involved, but you have lost the basis for placing the observation in a sequence. Reviewing a missing field can teach more than rereading a complete example. At the end of the session, keep only the few facts that changed your answer. They are the most useful prompts for a timed second attempt.

## Close the notebook and reconstruct the case

Start with a blank sheet and draw three boxes: design, deployed state and observed activity. Put a deployment requirement in the first box. Put a verified resource and its segment in the second. In the third, enter only what an incident record actually shows. Now try explaining each arrow. What evidence connects the requirement to the resource? What evidence connects that resource to an observation? A missing arrow is a better study target than another page of definitions.

Use the final minutes of a practice session to mark each conclusion as confirmed, plausible or unresolved. Then identify one piece of evidence that would move a plausible conclusion into the confirmed column. This gives your next lab a purpose. The exam badge recognizes administration of FortiDeceptor; being able to defend a decision about a deployment or investigation is a useful measure of progress toward it.
