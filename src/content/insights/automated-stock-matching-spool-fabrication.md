---
title: "Why Do We Still Do Manually What ERP Can Automate?"
description: "How a single button in an existing ERP screen helped reduce manual stock matching work in spool fabrication, and why pipe matching requires optimisation."
date: 2026-11-30
category: "ERP Consulting"
author: "ErsSoft Limited"
---

![Saving time in spool fabrication through automatic stock matching with a single button.](/images/insights/automated-stock-matching-spool-fabrication.webp)

## 1. Time Is a Business Resource

When businesses want to reduce costs, they often focus on materials, labour and energy. However, time is also an important business resource.

Manual tasks in an ERP system may seem small. But when people repeat them thousands of times, they can create a large amount of work.

An ERP improvement we made during my previous industrial experience in spool fabrication is a good example of this.

## 2. Identifying Which Spools Can Be Produced

One of the first steps in spool fabrication is to identify which spools can be produced using available stock.

We had already improved a separate feasibility check. It checked material requirements and available stock to create a list of spools that could be produced.

The staff decided which spools to work on. In most cases, they carried out stock matching for all spools on the list.

## 3. Manual Work in Work Preparation

Knowing that a spool can be produced does not mean it is ready for fabrication.

The work preparation team still needed to select the actual stock materials and link them to each spool in the ERP system.

Materials were managed in two different ways:

- **Materials counted in units:** elbows, flanges, reducers and other fittings.
- **Materials measured in metres:** pipes.

Staff used an existing ERP screen to match stock materials to spools manually. They repeated this task for each spool and its materials.

In large projects with thousands of spools, this work took a lot of time.

This raised a simple question:

**If the ERP system already knows the material requirements and available stock, why do we need to do this work manually?**

## 4. Automatic Stock Matching with a Single Button

We did not develop a new ERP application or create a new screen.

Instead, we added a button to the existing manual stock matching screen.

The process worked as follows:

1. The existing feasibility check created a list of spools that could be produced.
2. Staff selected the spools they wanted to work on.
3. Staff clicked the automatic stock matching button.
4. The ERP system checked the requirements for materials counted in units.
5. The system selected suitable materials from the project's own stock and automatically linked them to the selected spools.

Staff continued to use the same ERP screen. They also kept the responsibility for deciding which spools to work on.

The system simply automated the repetitive stock matching work for fittings and other materials counted in units.

## 5. Using the Project's Own Stock

An important rule was that each project had to use its own stock for automatic matching.

If a material was available in another project's stock, this did not mean the system could automatically use it.

The automatic matching process was limited to the stock of the relevant project.

This helped save time while keeping the existing stock management rules in place.

## 6. Why Did We Not Automate All Materials at the Same Time?

Matching fittings and matching pipes are different tasks.

Fittings are counted in units. Pipes are measured in metres, and matching them requires optimisation.

The main goals of pipe optimisation were to:

- Minimise pipe waste.
- Minimise the number of cutting operations.
- Make better use of available pipe stock.

The calculation also needed to include cutting allowances.

### A Simple Pipe Cutting Example

Imagine that we have a 1.30-metre pipe in stock. One spool needs a 1.00-metre piece, while two other spools each need a 0.60-metre piece of the same type of pipe.

Assume that each cutting operation requires a 0.10-metre cutting allowance.

| Description | Option 1 | Option 2 |
|---|---:|---:|
| Available pipe length | 1.30 m | 1.30 m |
| Required pieces | 1 × 1.00 m | 2 × 0.60 m |
| Total useful pipe length | 1.00 m | 1.20 m |
| Cutting allowance | 0.10 m | 0.10 m |
| Remaining pipe | 0.20 m | 0.00 m |
| Useful material percentage | 76.9% | 92.3% |

In this example, both options require one cut, assuming the existing pipe ends are suitable and no extra cuts are needed. The 10 cm cutting allowance is only an example, not a general industry standard.

The second option makes better use of this particular pipe. The remaining 0.20-metre piece in the first option may still be useful for another spool, so it is not necessarily waste.

However, the 1.00-metre requirement must still be met using another suitable pipe. A good optimisation process must consider all selected spool requirements, available pipe lengths, cutting allowances and cutting operations together.

This is why we planned the improvement in two stages:

| Stage | Scope | Status |
|---|---|---|
| Stage 1 | Automatic stock matching for materials counted in units | Successfully introduced |
| Stage 2 | Pipe stock matching optimisation and automation | Planned |

We did not wait for the pipe optimisation problem to be solved. We introduced automatic matching for fittings first and started saving time earlier.

## 7. Before and After the Improvement

| Process | Before | After |
|---|---|---|
| Spool feasibility check | Existing application | Existing application |
| Spool selection | Staff decision | Staff decision |
| ERP screen | Existing screen | Same screen |
| Stock matching for fittings | Manual | Automatic |
| Pipe stock matching | Manual | Manual |

The existing process remained in place. We simply added a button to automate repetitive work.

## 8. Small Tasks Can Create a Large Amount of Work

Imagine a project with 1,000 spools. Each spool requires an average of 10 manual material matching operations.

| Description | Value |
|---|---:|
| Number of spools | 1,000 |
| Matching operations per spool | 10 |
| Total manual operations | 10,000 |
| Time per operation | 30 seconds |
| Total manual processing time | 83.3 hours |

This is more than 10 eight-hour working days.

These figures are an example, not actual project measurements. They show the amount of manual work that automation could reduce. Actual time savings would depend on the time needed for automatic processing, checks and manual exceptions.

By reducing repetitive work, the work preparation team can spend more time dealing with material shortages, technical problems and other fabrication requirements.

## 9. Conclusion

ERP improvements do not always require new applications, new screens or large investments.

Sometimes, adding a single button to an existing screen can bring real business value.

The main goal of this improvement was to save time. We used existing ERP data and business rules to automate repetitive manual work.

We kept the decision-making responsibility with the staff and reduced the time needed to carry out their decisions.

We also introduced the simpler improvement first, while leaving the more complex pipe optimisation problem for a later stage.

**Creating value with ERP is not always about developing a new application. Sometimes, it is about using the existing system in a smarter way.**

---

**ErsSoft Limited | United Kingdom**

JD Edwards & Industrial ERP Consulting

Manufacturing • Steel • Welding • Spool Fabrication

*Creating Value Through Technology.*
