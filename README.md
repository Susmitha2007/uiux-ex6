# uiux-ex6

1. Solution ideation (hospital appointment app)
2. 
Known UX problem: Booking an appointment in a hospital app is often confusing, slow, and lacks clear information about doctors, times, and costs.​

Crazy 8s-style ideation (8 low-fidelity ideas, imagine 8 quick paper sketches):

Idea 1: “One-tap quick appointment” card on home screen: user taps “Book Now,” selects symptom from 3–5 icons, app auto-suggests nearest available doctor and time slot.

Idea 2: Symptom-based chatbot flow: conversational UI asks a few simple questions, then shows 3 recommended doctors with next available slots and fee estimates.

Idea 3: Calendar-first flow: user lands on a calendar, taps a date, then sees available time slots and doctors filtered by specialty for that day.

Idea 4: Doctor comparison list: after selecting a specialty, user sees a side‑by‑side list of doctors with rating, wait time, consultation fee, and “Next slot” badge.

Idea 5: Family profiles: home screen has “Book for Me / Mother / Father / Child” chips so user chooses profile first, then app filters doctors suitable for that age/condition.

Idea 6: “Urgent vs Routine” toggle: two big buttons – “Urgent (today)” and “Routine (this week)” – which pre-filter slots and doctors, reducing decision time.

Idea 7: Saved preferences: app remembers user’s preferred doctor and time; “Repeat last appointment” button auto-selects everything, user just confirms.

Idea 8: Transparent pricing and prep checklist: on each doctor card, show fee, insurance accepted, and a “What to bring / how to prepare” mini-checklist before confirming.

You can pick 2–3 of these and draw very rough screens to show input fields, buttons, and flows, keeping them clearly low-fidelity (boxes, labels, arrows etc.).​

2. User stories (hospital appointment app)
Format: As a [user], I want to [goal], so that [benefit].​

Personas (for context, not mandatory in story text):

Riya, 22, student, wants quick online appointments, hates complex forms.

Mr. Kumar, 55, has diabetes, wants to see his regular doctor easily.

Asha, 35, working mother, books for family members.

Example user stories:

As a busy student, I want to book an appointment in under two minutes, so that I do not waste time navigating complex screens.​

As a returning patient, I want to rebook my last doctor and time with one tap, so that I can avoid filling the same details again.​

As a caregiver, I want to manage multiple family profiles in the app, so that I can quickly book appointments for my parents and children.​

As a new patient, I want to compare doctors by ratings, fees, and next available slots, so that I can choose the best option for my needs and budget.​

As a patient with an urgent issue, I want to see same‑day appointment options clearly, so that I can get timely medical help without confusion.​

(If you need more, you can create variants for cancellation, reminders, or teleconsultation.)

3. Scenario for one user story
Select user story 3 (caregiver managing family profiles).

Scenario (narrative with context, emotions, tasks, environment):

Asha is a 35‑year‑old working mother who has just reached home after a long day at work and feels tired and a bit stressed because her 6‑year‑old son has had a persistent cough for a week. She sits on the sofa in her living room with her phone in hand, worried about finding a pediatric appointment for the next morning before school.​

She opens the hospital app and feels relieved to see separate profile chips for “Me,” “Husband,” and “Son,” instead of a long form every time. She taps on her son’s profile, chooses “Cough and cold” from a simple symptom list, and immediately sees three pediatricians with ratings, fees, and earliest available slots highlighted.​

Asha quickly compares them, selects the doctor with a convenient 8:00 AM slot, and confirms the appointment in a few taps, feeling her stress reduce as she gets a confirmation screen and an automatic reminder set for the morning. The environment around her is noisy with TV and family chatter, but the clear labels and minimal steps in the app help her complete the task without losing focus.​

You can convert this into a storyboard (frames: context → open app → choose profile → select symptom → compare doctors → confirmation).

4. Task flow diagram (ordering food via app)
Task: “Order a meal from a food delivery app.”

Describe the flow using standard flow symbols (you can redraw this neatly on paper):

Start

Action: Open food delivery app

Decision: Logged in?

If No → Action: Login / Sign up → then continue

If Yes → next step

Action: Choose restaurant or search for dish

Decision: Restaurant available in user’s area?

If No → Action: Show message / suggest alternatives → go back to “Choose restaurant”

If Yes → next step

Action: Browse menu

Action: Add items to cart

Decision: Minimum order value reached?

If No → Action: Prompt user to add more items → back to “Browse menu”

If Yes → next step

Action: Open cart and review order

Decision: Any special instructions?

If Yes → Action: Add special instructions

If No → continue

Action: Proceed to checkout

Decision: Delivery address confirmed?

If No → Action: Add / edit address → back to “Delivery address confirmed?”

If Yes → next step

Decision: Payment method selected?

If No → Action: Select or add payment method

If Yes → next step

Action: Place order

Action: Show order confirmation and estimated delivery time

End

On your diagram, use:

Oval for Start/End.

Rectangle for Actions.

Diamond for Decisions.

Arrows for flow direction.

5. Information architecture (IA) with card sorting + site map
Example: University website.

Card sorting (open or closed) in UX:

Card sorting asks users to group content items (cards) into categories that make sense to them, helping designers align the site structure with users’ mental models.​

In open card sorting, users also name the groups; in closed card sorting, they sort cards into predefined category names like “Admissions,” “Academics,” or “Campus Life”.​

Example items (cards) for a university site: “Undergraduate Programs,” “Postgraduate Programs,” “Admissions Process,” “Apply Online,” “Scholarships,” “Research Labs,” “Library,” “Hostel Facilities,” “Sports,” “Events,” “Alumni Network,” “Contact Us”. Suppose students group them roughly like this:​

Admissions: Admissions Process, Apply Online, Scholarships

Academics: Undergraduate Programs, Postgraduate Programs, Research Labs, Library

Campus Life: Hostel Facilities, Sports, Events

About & Support: About Us, Contact Us, Alumni Network

From this, you can draw a simple site map (hierarchical IA):​

Home

Admissions

Admissions Process

Apply Online

Scholarships

Academics

Undergraduate Programs

Postgraduate Programs

Research Labs

Library

Campus Life

Hostel Facilities

Sports

Events

About & Support

About Us

Alumni Network

Contact Us
