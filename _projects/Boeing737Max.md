---
layout: project
title: Holistic analysis of the Boeing 737 Max incident
description: Examining the 737 MAX crashes through an engineering ethics lens
technologies: [Engineering Ethics]
image: /assets/images/boeing737max.jpg
---

## Overview

Between October 2018 and March 2019, two brand-new Boeing 737 MAX 8 aircraft crashed within five months of each other: Lion Air Flight 610 off the coast of Indonesia and Ethiopian Airlines Flight 302 shortly after takeoff from Addis Ababa. Together, the two accidents killed 346 people. In both cases, an automated flight control system called the Maneuvering Characteristics Augmentation System (MCAS) repeatedly pushed the nose of the aircraft down based on a faulty reading from a single angle-of-attack sensor, and the pilots were unable to recover. The entire 737 MAX fleet was grounded worldwide for nearly two years.

## The Technical Root Cause

To compete with the fuel-efficient Airbus A320neo, Boeing chose to update the decades-old 737 airframe rather than design a new aircraft. The new, larger LEAP-1B engines had to be mounted further forward and higher on the wing, which changed the aerodynamics of the plane and gave it a tendency to pitch up at high angles of attack. Instead of a structural redesign, Boeing addressed this with software: MCAS would automatically trim the nose down when it sensed a high angle of attack. The critical design flaws were that MCAS relied on only one of the aircraft's two angle-of-attack sensors, it could activate repeatedly, and its authority had been increased late in development without a full reassessment of the risk. A single sensor failure, something that should never be able to bring down an airliner, was enough to do exactly that.

## The Human and Organizational Root Cause

The deeper problem was not the software itself but the decisions surrounding it. Boeing's business case depended on the MAX sharing a type rating with the older 737, so airlines could avoid costly simulator training for their pilots. Because of this, MCAS was left out of the pilot flight manual, and pilots were largely unaware that the system existed. An "AoA disagree" alert that could have warned crews of a faulty sensor was only functional on aircraft whose airlines purchased an optional indicator. On top of this, the FAA had delegated much of the certification work to Boeing's own employees through its Organization Designation Authorization program, which meant that the company was, in effect, helping to approve its own design under heavy schedule and cost pressure.

## Effects on Stakeholders

- **Passengers and their families:** The most severe and irreversible impact. 346 lives were lost, and the families of the victims have spent years fighting for accountability and answers.
- **Pilots and flight crews:** The crews of both flights were initially blamed in the public eye, even though they were never told that MCAS existed. Pilots everywhere lost some trust in the information they receive from manufacturers.
- **Airlines:** Carriers around the world had their MAX fleets grounded for about 20 months, losing revenue, cancelling flights, and seeking compensation from Boeing.
- **Boeing and its employees:** Boeing faced more than $20 billion in direct costs, a $2.5 billion criminal settlement with the U.S. Department of Justice, the firing of its CEO, and lasting damage to its reputation. Engineers who did raise concerns found themselves working in a culture that did not listen to them.
- **The FAA and regulators worldwide:** The FAA's credibility as the global standard for aviation safety was badly damaged, as other countries grounded the aircraft before the U.S. did. This led to congressional investigations and the Aircraft Certification, Safety, and Accountability Act of 2020.
- **Suppliers and the public:** Thousands of supplier jobs were affected by production halts, and the general flying public's confidence in the safety of air travel was shaken.

## Engineering Ethics Analysis

The first canon of the NSPE Code of Ethics states that engineers shall "hold paramount the safety, health, and welfare of the public." The 737 MAX is a clear example of what happens when this principle is weighed against cost and schedule rather than placed above them. Avoiding simulator training and competing with Airbus were legitimate business goals, but they shaped engineering decisions that should have been driven by safety first.

The case also shows a failure of honesty and transparency, which engineering codes require when communicating with clients, regulators, and the public. Leaving MCAS out of pilot documentation meant that the people most responsible for the safety of the aircraft in the moment did not have the information they needed to do their jobs. Informed consent, the idea that people exposed to a risk should understand it, was never given to the pilots or passengers.

A third principle is the danger of conflicts of interest. When the company building a product is also largely responsible for certifying it, there is constant pressure to interpret safety assessments favorably. Engineers have an obligation to avoid, or at least disclose, these conflicts, and regulators have an obligation to maintain real independence.

Finally, the incident highlights the importance of redundancy and fault tolerance as an ethical design choice, not just a technical one. Relying on a single sensor for a safety-critical system violated basic engineering practice. Similar to the Challenger disaster, it also reflects a normalization of deviance, where small compromises are accepted one at a time until a catastrophic risk is built into the system. Individual engineers have a duty to speak up when they see these risks, and organizations have a duty to create a culture where those concerns are heard and acted on.

## Reflection

Studying the 737 MAX made me realize that most engineering disasters are not caused by a single bad calculation, but by many small decisions made under pressure. As a mechanical engineer interested in system response and control, I found it especially meaningful that a control system, the kind of thing I enjoy designing, was at the center of this tragedy. Going forward, I want to remember that my responsibility does not end when the math works out; it extends to making sure the people who use my designs understand them and are kept safe by them.

Cover photo: "Southwest Boeing 737-8 MAX N8748Q BWI MD2" by Acroterion, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), via Wikimedia Commons.
