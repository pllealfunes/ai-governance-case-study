# AI Governance Case Study: Part 1, Scenario

> **Fictional exercise.** The company, people, tool and data below are made up for practice. This is not based on any real organization. I wrote the scenario and edited it with help from an AI assistant.

## 1. Company

Pluto and Clifford Vet Services is a veterinary office that treats household and farm animals. It has 100 employees.

## 2. The AI tool

The company wants to add an AI phone assistant (called "the phone assistant" here) to handle common calls to the front desk. It can:

- Take a refill request for a pet's medication when a customer calls. It only records the request and passes it to the vet. It does not approve refills.
- Send appointment reminders to customers.
- Confirm or cancel appointments.
- Take a message for the vet or a vet assistant.

## 3. Who uses it and who owns it

- **Daily users:** the front desk and administrative team.
- **Callers:** pet owners who talk to the assistant on the phone.
- **Accountable owner:** the office manager answers for how the tool is set up and used. The vet reviews anything that involves medication.

## 4. Data it touches

- Customer information (name, phone number, address)
- Pet information (name, species, age) and current medications
- Appointment records
- Call recordings or transcripts
- A third-party vendor runs the assistant, so this data is also processed by that vendor.

## 5. Concerns

1. **Payment details.** The assistant could have access to card details, or a caller could be asked to read them out. *Idea:* it never asks for or says card details. Payments go to a person.
2. **Urgent calls.** An emergency (for example, a pet that has eaten something toxic) could be missed, delayed or treated as a routine call. *Idea:* clear rules to pass the call to the front desk right away.
3. **Wrong person, too much access.** The assistant could share details with a caller who is not the owner, or share information about a pet the caller doesn't own. *Idea:* confirm the caller is the owner, and share information only for the pet in question.
4. **Medication errors.** A wrong refill or wrong medication detail could harm an animal. *Idea:* the vet reviews every refill, and the assistant never gives medical advice.
5. **Recordings and vendor data.** Call recordings and customer data could be kept too long or exposed at the vendor. *Idea:* limit what is stored and for how long, and ask the vendor how they protect it.

## Next

Part 2 is an AI risk register (5 to 8 risks) built from these concerns and mapped to the NIST AI Risk Management Framework and the OWASP Top 10 for LLM Applications.
