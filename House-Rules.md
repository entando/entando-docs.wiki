### Content
**1. General**
- Write in service of the objective.
- Minimum information necessary to explain the task and satisfy requirements.
- Minimum changes to default settings and processes.
- Separation of instruction and discussion (esp. when converting blog posts).

**2. Informational and Instructional Paragraphs**
- Refer to these [sample paragraphs](https://github.com/entando/entando-docs/wiki/Samples-of-Instructional-and-Informational-Content) for the style our documents should strive to maintain.

**3. Tutorial Structure**
- Organize the page with the following structure. Note: this is the recommended starting point, not a template. Add and remove sections as they are relevant.
  - _Introduction_
  - _Installation_
    - _Prerequisites_
    - _Installation Steps_
  - _Application Details_
  - _Resources_
    - _Source Code_
- Example: [Entando Customer Portal structure](https://github.com/entando/entando-docs/wiki/Sample-Tutorial-Sections)

### Tone
**1. Pronouns**
- Use “you” as needed, particularly for tutorials, to refer to the reader/user. 
- “We” can be used to refer to Entando as a company or application.
- Do not mix “we” and “you” when writing tutorials.

### Page Components
**1. Lists**
- General Guidelines:
  - Use lists for complex information with multiple attributes, e.g. within introductions.
  - Use periods as needed. Uniform use within a list.
  - Capitalize the first word.
- Instructional/Numbered Lists:
  - Steps should not include lengthy descriptions, just pointed instructions.
  - Instructions should always be numbered, even if there is just one.
- Bulleted lists:
  - Bullets should be concise for ease of scanning.

**2. Bolds, Italics, & Backticks**
- **Bold Text**:
  - Use to make documents easy to scan. 
  - Use sparingly; save this styling element for key thoughts, takeaways, questions.
  - Use for headers to better organize a page or draw attention to a section.
- _Italics_:
  - Minimize use except for titles of books or magazines.
- `Backticks`:
  - Use backticks for commands & code only.


**3. Links**
- Use links to explain related concepts or tools, instead of digressing from product information.
- Do not overuse external links because they will often change, leading to ‘link rot”. Periodically check that the external sites are maintained.
- Internal links should always be relative links.
- Never link to source code READMEs for instructions. Instead, restate source code information explicitly. 

**4. Placeholders**
- Placeholder text denoting user-specific substitutions should consist of an instruction in all caps that begins with "YOUR" and uses hyphens to separate words, e.g. YOUR-INGRESS-IP.

**5. Images**
- Images should be included as needed to illustrate a concept or instruction.
- Image content should be limited to essential visual elements:
  - Images should be confined to the portion of a UI or component under discussion, such as an MFE graphic or menu. 
  - Page headers and extraneous elements should be omitted to alleviate the burden of image maintenance necessitated by updates.
- Recommended tools:
  - 
- Use scaling to compress images via pixel interpolation. It is recommended to target 72 pixels per inch and a width of 10-14 inches.
- Images should not exceed 100kb to avoid noticeable latency in rendering. Compress images via [www.tinypng.com](www.tinypng.com) to reduce file size while maintaining quality. 
- Allow the Vuepress and CSS configurations to default image dimensions. If necessary, hardcode either the height or width parameter to force image scaling. Do not hardcode both the height and width to avoid skewing proportions.

### Conventions
**1. Acronyms and Initialisms**
- Explicitly define immediately following first use of term, e.g. micro frontend (MFE).
- Do not include if the term will not be repeated 3x or more on the same page.

**2. Common Formats**
- Refer to [this list](https://github.com/entando/entando-docs/wiki/Format-of-Common-Terms) to ensure that terms are formatted appropriately and consistently.
- Refer to [Entando's Glossary](https://docs.google.com/spreadsheets/d/1pwazc1a54jevudxCwFJ3LD--H0w7wKh-DgO3lG7EYrI/edit#gid=1667142327) for a complete list of terms related to our product.

**3. Capitalizations**
- Capitalize a singular noun when “Entando” precedes it to indicate a proprietary entity (e.g. Entando Application).
- Do not capitalize a plural noun when “Entando” precedes it; plurality presumes generalization (e.g. Entando bundles).