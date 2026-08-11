## 1. Consolidated Conceptual Model
<img width="1377" height="1124" alt="WhatsApp Image 2026-08-10 at 22 31 59" src="https://github.com/user-attachments/assets/15f96291-1b40-48d3-8673-1b3643d5a253" />
## 2. Glossary of Classes

| Class | Purpose |
|---|---|
| **User** | Base class for any registered account in the system. Holds shared login credentials and contact data. It is never used on its own — every real account is either an `Adopter` or a `Veterinarian`. |
| **Adopter** | A `User` who wants to adopt pets. In addition to the basic account data, it stores information the shelter needs to evaluate a candidate (housing type, experience, earnings), and can request, cancel, or trial an adoption. |
| **Veterinarian** | A `User` employed by a `Shelter` who is responsible for medical checkups and vaccination records of the pets. |
| **Shelter** | The organization that manages pets, employs veterinarians, and publishes events. It is the entity that registers and updates the pets available for adoption. |
| **Pet** | An animal hosted by a `Shelter`. Stores biological data (species, breed, age, sex, size, weight), health status, adoption status, and photos. |
| **Adoption** | The formal record created once an adoption is confirmed. Links an adopter to the process and triggers the post-adoption `FollowUp`. |
| **AdoptionRequest** | A formal application submitted by an `Adopter` asking to adopt a specific `Pet`. Can be sent, cancelled, or have its status changed (e.g., accepted/declined) by the shelter. |
| **TrialRequest** | A request for a trial (probation) period with a pet before committing to a final adoption. |
| **Return** | The record created when a pet is given back to the shelter, generally as the outcome of a `TrialRequest` that did not succeed. |
| **FollowUp** | A post-adoption check-in performed by a veterinarian to monitor how the pet is adapting after being adopted, including scheduling the next visit. |
| **MedicalHistory** | The clinical record of a pet: vaccines applied, diseases, treatments, and sterilization status. |
| **Notification** | A message sent to a user (currently modeled as sent to an `Adopter`) to inform them about relevant events in the system (e.g., a request status change). |
| **ShelterEvent** | An event organized by the shelter, such as an adoption fair or a vaccination campaign. |
| **Review** | Feedback (rating + comment) left by an adopter after interacting with a pet or the shelter. |

---

## 3. Glossary of Associations

| Association | Participants | Cardinality | Meaning |
|---|---|---|---|
| *(generalization)* | Adopter → User | — | An Adopter **is a** User. |
| *(generalization)* | Veterinarian → User | — | A Veterinarian **is a** User. |
| **employ** | Shelter → Veterinarian | 1 → * | A shelter employs several veterinarians. |
| **do** | Veterinarian → FollowUp | 1 → * | A veterinarian performs many follow-up checkups. |
| **has** | Adoption → FollowUp | 1 → 1 | Each adoption has one associated follow-up. |
| **assign** | Adoption → Adopter | 1 → 1 | Each adoption is assigned to exactly one adopter. |
| **receives** | Adopter → Notification | 1 → 1..* | An adopter receives one or more notifications. |
| **create** | Shelter → Notification | 1 → 1..* | A shelter generates the notifications sent out. |
| **register** | Shelter → Pet | 1 → * | A shelter registers (owns) many pets. |
| **organize** | Shelter → ShelterEvent | 1 → * | A shelter organizes several events. |
| **attends** | Veterinarian → Pet | 1..* → * | Veterinarians attend to (treat) pets. |
| **request** | Adopter → TrialRequest | 1 → * | An adopter can submit several trial requests. |
| **write** | Adopter → AdoptionRequest | 1 → * | An adopter can submit several adoption requests. |
| **receives** | Pet → AdoptionRequest | 1 → 0..1 / * | A pet can receive one or more adoption requests. |
| **genered** *(generated)* | TrialRequest → Return | 1 → 1..* | A trial request can result in one or more return records. |
| **had** | Pet → MedicalHistory | 1 → 1..* | A pet accumulates one or more medical history entries. |
| **receives** | Pet → Review | 1 → * | A pet can receive several reviews. |

---

## 4. Questions for the Client

| # | Question | Answer |
|---|---|---|
| 1 | Can a `Pet` have more than one **active** `AdoptionRequest` at the same time, or must the shelter accept one before others can be considered? | Yes, multiple adopters can apply for the same pet; the shelter accepts one, which auto-declines the rest. |
| 2 | Does the `Adoption` class need a direct reference to the `Pet` and the `AdoptionRequest` it originated from, or is that relationship handled only through `Adopter`? | Yes, `Adoption` should reference both directly for traceability, not rely only on `Adopter`. |
| 3 | Is a `Return` always required when a `TrialRequest` fails, or can a trial simply expire/end without generating a `Return` record? | A `Return` is only created if the pet is physically given back; a trial can also simply expire with no return needed. |
| 4 | Does `FollowUp` only apply after a confirmed `Adoption`, or is it also used to monitor pets during a trial period? | Only after a confirmed `Adoption`; trial periods are tracked through `TrialRequest`/`Return` instead. |
| 5 | Can only the `Shelter` create `Notification`s, or should `Veterinarian`s and `Adopter`s be able to trigger them as well (e.g., a vet notifying about a health update)? | Only the `Shelter` creates notifications; other roles trigger events that the shelter turns into a notification. |
| 6 | Is a `Review` tied to a specific `Pet`, to the `Shelter` as a whole, or to a completed `Adoption`? | Tied to the `Pet`, since the diagram models the `Pet–Review` association directly. |
| 7 | Does a `ShelterEvent` involve specific `Pet`s (e.g., an adoption fair featuring certain animals), or is it independent of the `Pet` class? | Independent for now; events are general shelter activities, not linked to specific pets. |
| 8 | Is `Pet.adoptionStatus` the single source of truth for whether a pet is adopted, or should that be derived from the existence of an `Adoption` record? | `Pet.adoptionStatus` is a cached/display field; the `Adoption` record is the real source of truth. |
| 9 | Can one `Adopter` have more than one active `Adoption` at the same time? | Yes, an adopter can complete multiple separate adoptions over time. |
| 10 | Should `User.status` (boolean) represent something like "active/inactive account," and if so, who is allowed to deactivate a user? | Yes, active/inactive account flag; only the `Shelter` (admin role) can deactivate a user. |