# Related work structure #


## Smart home ecosystem ##

Devices on our homes collect data about the environment around them and send that data to other domains besides ones needs for normal functioning. Normaly the user don't even know that is happening, or if the user is aware of that, it does not have a method to inspect that information.

What do these devices actually send, and to whom?


kemp 2025, Jakaria et al. 2024, Hu et al. 2023, Haney et al. 2021, Haney et al. 2025

## Privacy risks ##

Evidences show that non-essential and advertising-related flows are routine.
16 of 31 tested devices contacted at least one destionation that could be blocked withou losing thei main functions. Existing blocklists performed poorly on IoT traffic. (Mandalari et al.2021). A device communicating with a third party is not automatically a privacy violation.

A non-essential or advertising-related flow is not necessarily unacceptable to every user.

Knowing the destination does not prove which data was sent.


Mandalari et. al 2021, Iqbal et al. 2023, Anselmi et al 2024, Ahmad et al 2022, Manadhar et al. 2022, Hu et al. 2023, Yu et al. 2024, Haney et al. 2021

These studies label a flow "tracking" or "non essential" once, for every user, and most give contact or purpose evidence, not content evidence. They are written for researchers and regulators, nothing reaches the household. THey also do not ask whether a given person find a given flow acceptable.

Is every flow a privacy problem, and for whom?


## What makes a data flow acceptable ##

Even in the same context, data type and purpose, the acceptability is judged differently by people, so the reference must be the person's interpretation of all variables.

Nissenbaum 2004, abdi et al. 2021, Frik et al. 2025, Zhang et al. 2026(CHI'26), Abdi et al. 2021, Marky et al. 2024, Flemings et al. 2026, Kqiku and Reinhardt 2026, Haney et al. 2025, Frik et al. 2025, Khatun et al. 2026


We see that privacy acceptability is contextual, but how contextual norms are interpreted varies
between individuals. We can't also state that "privacy is purely individual" and "privacy is purely contextual". Abdi 2021 and Frik 2025 show that context, above all recipient and purpose, dominates. Marky 2024, Flemings 2026 and Kqiku and Reinhardt 2026 show that individuals still differ. But we can't claim that owners nd bystanders judge differently because Frik 2025 found no significant difference by role.

Possible scope is the assitant judges data sharing against the preferences of the user who
configures it. Other household members, friends visiting or domestic workers are also affected by
what devices send. We can place supporting several stakeholders for future work

Limitations: These studies define acceptability on hypothetical situations. They neither build a mechanism nor look at what a device actually sends (except Khatun 2026,
which measures reactions only).

If acceptability depends on how each person reads the context, the person
has to be involved. Can users manage this themselves?

## User-centric privacy management and its limits ##

When confronted with privacy questions, control matters to users, but the mechanisms available to them fall short for three main reasons:

They depend on vendor cooperation or data exposure

They push the decision onto the user flow by flow

They are rarely validated in real homes

Pinto et al. 2026 (FoT-PDS), Manandhar et al. 2022, Zhang et al. 2025 (SoK), Orlowski and Loh
2025, Bombik et al. 2022, Jin et al. 2022a, Vanden Bos et al. 2024, Windl et al. 2022 / Windl et al. 2023, Zhang et al. 2025 SoK, Chhetri and Motti 2022, Xu et al. 2025


The SoK describes the landscape

Can an assistant carry part of that judgement on the user’s behalf or help him make a
informed decision?

## Personalized Privacy Assitants ##

PPAs learn a user’s preferences and in the majority of PPAs designs, they notify, recommend or decide on their behalf. The idea has been shown to work on mobile, and it has been carried into the IoT and the smart home.
Most evidence about users concerns are how much they want to delegate, and not which data
sharing they accept.

Literature often blurs three main concepts.

Privacy concern: (How personal information is handled) Kqiku and Reinhardt 2026. Khatun 2026 did not predict behaviour

Privacy preference: (Which information sharing a person accepts in a particular situation) Examples with different recipients, purposes, and types of data(Abdi 2021; Frik 2025); 
A user’s own past decisions (Flemings 2026)

PPA autonomy preference: How much decision-making the person whats to delegate to an assitant (Notify, recommend and decide (Marky 2024))

Few PPAs are evaluated with users, and most are not built for the smart home
Most of their user evidence concers autonomy preferences rather than data-sharing preferences.
Above all, PPAs need something to decide on

Xu et al. 2025, Morel et al 2025, Marky et al. 2024, Abul and Bilgen 2025, Ayci et. al 2023, Chang and Barber 2025, Pinto et al. 2025, Shanmurgarasa et al. 2022, Brandão et al. 2022 



How do PPAs decide, and what do they decide on? 

## How PPAs decide ##

PPAs and other preference-aware systems differ in three main steps: how they acquire the user’s
preferences, how they represent them, and how they turn them into a decision. Compared on
these steps, two things stand out. Preference-based decisions on actual data exist only where
a system has specialised access (IoTWatcH, Lola, PFirewall). 
And personalised reasoning stays hard even when a system has the user’s past decisions (ARIEL).

### Acquuisition ###

Preferences are obtained as past decisions(Brandão, ARIEL) 
Dialogue (Zhan)
Natural Language (Privacy Oracle)
Survey Answers (Lobner)
Label toggles(IoTWatcH)
Rules and templates written by the user (Lola, PFirewall)

Recipient, purpose and data type are the dimensions where studies vary (Abdi et al.2021)
None of the three systems that work on actual data acquires purpose.

### Representation ###

Learned profiles and models, cases, logical premises, natural language, label toggles and policy languages. Only the policy languages and label toggles are applied to actual data, and they are narrow.

### Decision ###

ARIEL show that personalised reasoning is hard even with users history. LLMs prompted with general contextual privacy norms fail to capture individual preferencesm and feeding prior fecisions in as examples gives unreliable and opaque reasoning. Combining the LLM with rule-based entailment reduces the F1 error for appropriate judgement by up to 40.6.

Context is not new. Firewall's policy format supports contextual conditions, for example "during the sleep mode, no data should be sent out from the devices in bedrooms" (Chi et al. 2021). What is missing is context combined with recipient, purpose and data type, juged for a person, on traffic a closed device sends.

Generic risk. The three risk-based systems define risk in three different ways, and none of these is relative to the person (Chang and Barber 2023, Abul and Bilgen 2025, Pinto et al 2025). Khatun et al. 2o26 found that general concern did not predict behaviour, but expectation mismatch did. A generic score cannot capture that.


What they decide on. The PPAs and preference models decide on requests, registries,
policies or hypothetical scenarios, which assumes devices or vendors will declare, register or
request. Orlowski and Loh 2025 argue vendors have no incentive to do so, and Manandhar
et al. 2022 show declared practices are unreliable. The systems that decide on actual data get
it through specialised access 


Limitations: PPAs and preference models judge against the person, but on declared,
requested or hypothetical flows. The systems that apply preferences to actual data need
specialised access, and the preferences they express are narrow.

Other tools do look at what devices actually send. What do they judge it
against?

==================================================================================================

==================================================================================================


## What existing tools tell the user about real data sharing ##