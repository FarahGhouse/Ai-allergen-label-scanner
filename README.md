# AI Allergen Label Scanner

SDG Alignment: SDG 3 (primary), SDG 10 (secondary)

# Problem 

**Who Is Affected:**
Harold is a fictional 64-year-old San Jose resident with age-related vision changes. He is buying ingredients to help bake a cake for his granddaughter, who happens to be allergic to soy. Harold tries to read the ingredients list on the label of icing, but isn't able to because the text is too small and crowded. He does not have much time to shop and cannot find a store employee to help.

**What Breaks Down Today?**
The allergen information Harold needs is printed on the label, but he cannot read it at the moment. Without this information, he must either guess and risk a serious allergic reaction from someone he loves or leave the store without the necessary ingredients.

Labels may also use technical or indirect wording, such as “may contain traces of soy,” or ingredient names that do not directly say “soy”. This makes allergens easy to miss, even for people with good eyesight.

Existing options, such as magnifiers or phone zoom features, may not be enough. They help users enlarge the text but still require them to find and interpret allergen terms on their own.

Barcode-scanning apps may also be unreliable because their databases may not include bakery items or may contain outdated information. Asking a store employee depends on someone being available and knowing the product’s ingredients.

As a result, people who are most exposed to the risk—such as family members with food allergies—may depend on a shopper who cannot read the label.

**Why Not Use Something Simpler?**
A camera zoom feature or magnifier can help with reading but does not interpret allergen terms.

Barcode-scanning apps depend on databases that may be outdated or may not include the product. Asking store employees depends on staff availability and their knowledge of the ingredients.

Our prototype reads the label directly from the product in the person’s hand. It also answers questions about the label in plain language.

 **Scope and Limitations:**
This is a prototype that uses synthetic or non-identifying label photos. It reports what is written on the label, and users  enter the ingredient they are trying to avoid and our system will let them know if it found that ingredient in the label. 

The prototype will never declare that a product is completely “safe.” Users should always verify allergen information with the product packaging or a qualified professional.

# AI Capability 

**Failure Point:**
Harold can’t read the ingredient list on the label. The information exists but it’s too small and crowded for him to read in the moment. 

**Capabilities Used:** 
Lab 3 (image recognition) and Lab 2 (structured data extraction). Lab 3 takes a picture and has a question as input (multimodal input). That matches Harold's situation where the label is a physical object he can take a picture of, and his question (“does this contain soy?”) is about what the image says. Simple zoom or a magnifier won’t be able to answer that question, and a barcode lookup can’t read a backer label that isn’t in its database. Lab 3’s output showed that we can use code to identify and describe, or if anything appears in the images we upload. So in Harold’s case, he could upload his own picture of an image ingredients list and input his allergen soy, and the agent will say if its found the ingredients or if its produced in the same facility that soy is. 

A paragraph of text from a model is hard for code to check. Lab 2 constraints the output to a fixed schema, so every response has the same fields. Those fields are product name, ingredient list, “contains” statement, “may contain” statement, and legibility. This allows for our own code to validate the result and compare it against the allergens to avoid. In lab 2 we observed how code was used to extract specific information from a crowded sentence. For example, it extracted an address from a complaint message. Using what we learned from lab 2, we can use the code to identify our chosen fields so that the important information about possible included allergens doesn’t get mixed in with unnecessary information and accidentally misread. For example, sometimes desserts have suggestions on the back of what could be included with the dessert. Harold only needs to know if it contains soy, not if it would pair nicely with  a soy product. With our constraints, the code should only extract the part about whether it contains soy and ignore what the dessert is suggested to be paired with. 

Lab 3 reads the label and Lab 2 turns what it reads into a record that software can check. The image step alone would give Harold unstructured text with no way to validate it. The extraction step alone has no picture to extract from. The output of one is the input of the other. 

**Extracted Facts vs. Inferred Judgements:**
Extracted Facts (what the AI does) -  Reads the ingredient text, “contains” and “may contains” statement

Inferred Judgements (what the AI does NOT do) - decide that a product is “safe”. Matching allergens is done by our own code against a fixed synonyms list (for example, casein = milk) and any unclear label is flagged for a person to check.

#Workflow 

**Overview:** input → API call → validation → local processing → shopper output or human review

| Stage | What happens | Where it runs | 

| 1. Input | A nonidentifying photo (PNG/JPEG/WEBP) of a packaged-food label, plus the allergens to avoid (for example, `["milk"]`), entered by the shopper. In the prototype the allergen list is typed into the notebook. | Colab |

<img width="297" height="982" alt="Screenshot 2026-11-30 at 11 19 49 AM" src="https://github.com/user-attachments/assets/fffbf040-f795-4d63-89f7-f74463872102" />

<img width="403" height="112" alt="Screenshot 2026-11-30 at 11 22 45 AM" src="https://github.com/user-attachments/assets/6dc33c2b-d8be-49a9-8724-5a44125de715" />

 | 2. API call | The code reads the image bytes, confirms they are a real image, sets the file type from the actual format, and sends the photo and the prompt to Gemini (`gemini-3.5-flash-lite`). Temporary errors (429, 500, 503, 504) are retried up to 3 times with a short wait. | Sent to Gemini | 

<img width="654" height="206" alt="Screenshot 2026-11-30 at 11 23 14 AM" src="https://github.com/user-attachments/assets/57719ea9-998f-4b5d-b4ce-48c695748b5d" />

| 3. AI response | Gemini returns one JSON record that follows the schema below. | Returned to Colab | 

| 4. Validation | If no valid record comes back, the label goes to a person. Otherwise the code checks legibility, the ingredient list, and whether we have terms for the requested allergen. | Colab |

 | 5. Local processing | Our own code searches the ingredients, contains statement, and may-contain statement for terms from a short synonym list (for example, casein = milk) and assigns a status. | Colab | 

<img width="632" height="184" alt="Screenshot 2026-11-30 at 11 23 46 AM" src="https://github.com/user-attachments/assets/8e38f389-b856-4ab5-a864-962f303aa4cb" />

| 6. Output and next actor | The result is logged as one row in `label_results.csv`. The shopper gets a plain-language message, or the label is routed to a store employee or helper. | Colab → shopper or helper |

<img width="631" height="112" alt="Screenshot 2026-11-30 at 11 24 15 AM" src="https://github.com/user-attachments/assets/284fbe3e-2a60-4da4-8847-c589368033b2" />

**API boundary:** Only the label photo and the prompt leave Colab. Gemini reads the label. Every decision about the result (validation, allergen matching, status, who acts next) is made by our own code.

## Instructions (prompt)
 ``` You are reading a food product label for a classroom prototype. Read ONLY what is printed on the label. Do not guess or fill in missing words. Do not say whether the product is safe or unsafe to eat. If the text is blurry, cut off, or too small to read reliably, set legibility to "partial" or "poor" and explain why in confidence_note. If a field is not visible on the label, write "not visible". ``` 

The prompt tells the model to extract and not to judge. "Do not guess" and "not visible" limit invented ingredients, and "do not say safe" keeps the safety judgment out of the model.

 ## Schema 
class LabelRecord(BaseModel): 
product_name: str 
ingredients_list: str 
contains_statement: str 
may_contain_statement: str 
legibility: Literal["good", "partial", "poor"] confidence_note: str 
`legibility` is limited to three values so our code can test it, and the may-contain statement has its own field so it can be treated differently from the ingredient list.

 ## Validation and matching rules
-**No valid record** (a failed call, or a response that does not fit the schema): status `HUMAN_REVIEW`. 
- **Legibility is "partial" or "poor," or the ingredient list is empty or "not visible":** status `HUMAN_REVIEW`, and no allergen check is run.
 - **The requested allergen is not in our term list:** status `HUMAN_REVIEW`.
 - **Allergen term found in the ingredients or contains statement:** `FOUND_IN_INGREDIENTS`. 
- **Allergen term found only in the may-contain statement:** `FOUND_MAY_CONTAIN_ONLY`. The message quotes the label's wording and says it is a warning, not an ingredient.
 - **No term found in the text we could read:** `NONE_FOUND`. The message says this is not a safety check and tells the shopper to verify the full package.
 - The system never says a product is "safe." Matching uses whole words only, so "nut" does not match "nutmeg."

 ## Human actions
- `next_actor` is "Shopper" for FOUND and NONE_FOUND results, and "Store employee or helper" for HUMAN_REVIEW. In this classroom prototype, the review queue is the `next_actor` column in the logged table and CSV. 
- The reviewer reads the physical label for the shopper. The shopper makes the final decision.

## Example Run 

<img width="568" height="985" alt="Baking_Powder" src="https://github.com/user-attachments/assets/2dd402a1-f8a0-480e-82c2-cc7e578c1ff7" />

Final status and message:

<img width="624" height="176" alt="Screenshot 2026-11-30 at 11 26 16 AM" src="https://github.com/user-attachments/assets/79a80882-9450-452f-8f35-ae985382ebea" />


Image 2 was labeled for Human_Review because the legibility was partial: 

<img width="623" height="122" alt="Screenshot 2026-11-30 at 11 26 24 AM" src="https://github.com/user-attachments/assets/347b6196-6081-4dbf-9144-734741a896f1" />

**How to rerun:** Add your own Gemini API key to Colab Secrets as `GEMINI_API_KEY`, run the notebook top to bottom, and upload your own nonidentifying label photos when prompted. No key is stored in this repository.

# Edge Case Test

**Process:** After the prototype ran on four label photos, we asked Gemini to act as a red-team tester and suggest six edge cases (prompt and output are preserved in the notebook under "Edge Case Elicitation"). The suggestions were treated as candidate tests only, not as proof that a failure occurred.

**Failure we addressed:** We chose to address Edge Case 5, cross contamination ambiguity because our own run matched this suggestion. On the baking powder label, milk was not listed as an ingredient, but it was stated that the baking powder was made in a facility that also processes milk. The system returned the status FOUND, the same status it gave Betty Crocker icing, where soy is listed as an ingredient. Only the message text told the two situations apart. The six suggestions listed here come from our first run of the prompt. A later clean run returned a different set, and only the latest outputs are preserved in the notebook.

**Who is harmed:** A shopper like Harold, who is buying for family members with a soy allergy and cannot read the label himself, would see one shared status for two different situations: "this is an ingredient" and "this might be cross-contaminated." Those call for different decisions, and one status hides the difference.

**Expected behavior:** An allergen found only in a may-contain or facility statement should be reported as such, still shown as an alert, with the label's exact wording. The system should never describe the product as safe.

An allergen found only in a may-contain or facility statement should be reported as such, still shown as an alert, with the label's exact wording, and the system should never describe the product as safe.

**Retested using the same four photos**

Before Table:

<img width="622" height="140" alt="Screenshot 2026-11-30 at 11 27 43 AM" src="https://github.com/user-attachments/assets/45221f66-ffd9-4dbb-9244-12808a2985a8" />

After Table:

<img width="775" height="313" alt="Screenshot 2026-11-30 at 11 27 50 AM" src="https://github.com/user-attachments/assets/0348b3a7-279d-473a-9cb1-107701ada57a" />

**What the fix did not address:** The Granola Bar photo was clear, yet Gemini returned no text on the original run and on three repeated attempts (finish reason: RECITATION). We did not confirm the cause. The system failed safe by sending the label to a person, but the review queue did not record why, and the shopper received no allergen information for a label that was easy to read. We left this unresolved.

**Cost of the fix:** The shopper must now understand two kinds of alert instead of one, which is more to read for someone who already struggles with small print. The code also cannot judge what a facility statement means, so a label that says "dedicated equipment" still triggers a match, and the shopper must read the wording.

# Oversight and Tradeoff
**Who controls the system and who decides:**
In this classroom prototype, our team controls the prompt, schema, and matching rules. The AI supports a decision and does not replace one. Gemini only reads the label, our code only searches the text it returns, and the shopper decides whether to buy the product. The system never states that a product is safe.

**Where human review occurs:**
A label is sent to a person (a store employee or helper, simulated by the next_actor column in label_results.csv) when any of these happen:
- Legibility is "partial" or "poor." Example: the Chocolate Fudge photo was very blurry, the product name was readable but the ingredients were not, and the system flagged it without running an allergen check.
- The ingredient list is missing or "not visible."
- The shopper enters an allergen our term list does not cover.
- No valid record is returned. Example: the Granola Bar photo, which returned no text (RECITATION).

**Human responsibilities:**
- The reviewer reads the physical label and tells the shopper what it says.
- The shopper reads any FOUND_MAY_CONTAIN_ONLY warning and its exact wording and makes the final choice.
- A NONE_FOUND result is not a safety check. The message tells the shopper to verify against the full package.

**Tradeoffs of using AI instead of human work:**
- *Availability vs. reliability:* The tool works when no employee is nearby, which was Harold's problem, but it can misread or fail. In our tests it failed safe, yet one clear label (Granola Bar) was blocked with no explanation, so the person the tool is meant for got nothing.
- *Staff time:* The review rule protects against unreliable readings, but every flagged label needs a person's time, and in a real store that person may not be available.
- *More alerts to read:* Separating ingredient matches from may-contain warnings gives the shopper more accurate information but more to interpret.

- *Narrow matching:*
Our synonym list covers six allergens and is a classroom sample, not an authoritative source. It should be checked against an official allergen list before any real use.
- *Small evidence base:* Four photos show that the workflow runs and that one failure was fixed. They do not show reliability across other labels, lighting, packaging, or languages.

**Data handling:**
We used nonidentifying photos of packaged goods only. A real deployment would need a decision about where photos are sent and stored.
