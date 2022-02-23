# Entando Style Guide

## General Writing Tenets

1. Value the reader’s time more than your own.

2. Justify product existence by demonstrating the value early on in the document.

3. Tone should be author-agnostic. Content must be factual with no bias, interpretations, or speculation.

4. Language should be clear. The goal is for content to be understandable and unambiguous using minimal and simple language.

5. Language should be concise. Eliminate non-essential, duplicate or introductory language.

6. Writing should be data-rich. More number of words should be dedicated to inform the reader of what, where, when, how, or why in a given paragraph such that it is dense with information. When describing something, use adjectives that are quantifiable such as maximum, or majority. Quantities should be numeric and represented by a value/range, order of magnitude, or percentage.

7. Editing should be a crucial part of the writing process. 

## Technical Writing Guidelines

### Language
**1.** [**Active vs passive voice**](https://www.grammarly.com/blog/active-vs-passive-voice/)
- Use active voice to achieve fewer words, livelier reading and improved communication.
- Maintain a 2:1 ratio of active voice (subject acts on object) to passive voice (subject acted upon).

**2. Verbs**
- Use simple tenses when possible:
  - Simple tenses are present and past, e.g I go, she went.
  - Avoid future or progressive tenses such as: is going, will be going, they will go, was going.
- Use present tense as much as possible:
  - Staying in the present is important when describing the operation of modern electronics or software.  It’s normal to expect to move into the future tense when describing two successive events.  However, the present tense effectively implies the instantaneous nature of sequential computing operations.
  - Exceptions to the present tense are past actions and future plans.
- Verbs usage (reference [BC Campus Tech Writing Essentials](https://pressbooks.bccampus.ca/technicalwriting/chapter/importanceverbs/)):
  - Avoid separating the subject and verb with words or phrases that could create confusion.
  - Place the verb near the beginning of the sentence (and close to the subject).
  - Maintain a high verb/word ratio.
  - Avoid “to be” verbs (am, is, are, was, were, being, been, be) in favor of verbs describing the action.
  - Convert nouns from verbs (i.e. a condition of action ending in -ment, tion, al, ization, etc.) and abstract nouns into verbs.

### Audience
**1. General guidelines**
- Write to your audience. 
- Consider that people read technical documents for different reasons and possess varying levels of technical expertise. The target audience dictates the level of detail and technical terminology. 

**2. Audience Strategies**
- Strategies for writing to experts:
  - If your audience consists solely of subject experts, you may not need to give extensive background or define key [technical terms](https://web.mit.edu/course/21/21.guide/techterm.htm) or [acronyms](https://web.mit.edu/course/21/21.guide/acronyms.htm).
  - If your audience includes general experts, provide sufficient background information and define any terms that might be unfamiliar.
  - Do not only present a concept to an expert. Also explain its parts and processes in detail.
- Strategies for writing to mixed audiences:
  - Begin with an [executive summary](https://web.mit.edu/course/21/21.guide/abstract.htm#exec-sum) to present the gist of your document in understandable language.
  - If appropriate, create separate documents for each [audience type](https://web.mit.edu/course/21/21.guide/aud-type.htm). Or, segment the document into [sections](https://web.mit.edu/course/21/21.guide/sections.htm) targeting different audiences. Include in the [front matter](https://web.mit.edu/course/21/21.guide/front.htm) or [introduction](https://web.mit.edu/course/21/21.guide/introduc.htm) a short discussion of which sections are appropriate to each type of reader and to what [purpose](https://web.mit.edu/course/21/21.guide/purpose.htm).
  - If many of your readers are not experts, place all lengthy technical discussion in [appendices](https://web.mit.edu/course/21/21.guide/appendix.htm) that are referred to within the [main body](https://web.mit.edu/course/21/21.guide/body.htm).
  - Explain all [technical terms](https://web.mit.edu/course/21/21.guide/techterm.htm) thoroughly in any section that may be read by a [lay reader](https://web.mit.edu/course/21/21.guide/laypers.htm).
  - Include an exhaustive [glossary](https://web.mit.edu/course/21/21.guide/termlist.htm) explaining all technical terms in either the front matter or the [end matter](https://web.mit.edu/course/21/21.guide/back.htm).

## House Rules

### Writing Style
**1. General**
- Limit details and explanations to company contributions, which are concepts, processes and solutions. Supplementary information and prerequisites must be referenced to provide context and clarity, but the reader should be pointed to the source material via external links.

**2. Introductions**
- Explicit Goals:
  - Clearly state the purpose of the document. 
  - Tutorial: explain the objective and motivation.
  - Informational document: educate the audience (e.g. wrt a concept or feature).
- Implicit Goals:
  - Establish a relationship with the reader.
  - Create trust and credibility.

**3. Tutorials**
- Structure:
  - Organize the page with the following structure. Note: this is the recommended starting point, not a template. Add and remove sections as they are relevant.
    - _Introduction_
    - _Installation_
      - _Prerequisites_
      - _Installation Steps_
    - _Application Details_
    - _Resources_
      - _Source Code_
  - Example: [Entando Customer Portal structure](https://github.com/entando/entando-docs/wiki/Sample-Tutorial-Sections)
- Content:
  - Write in service of the objective.
  - Minimum information necessary to explain the task and satisfy requirements.
  - Minimum changes to default settings and processes.
  - Separation of instruction and discussion (esp. when converting blog posts).

**4. Informational and Instructional Content**
- Refer to these [sample paragraphs](https://github.com/entando/entando-docs/wiki/Samples-of-Instructional-and-Informational-Content) for the style our documents should strive to maintain.

### Tone
**1. Pronouns**
- Use “you” as needed, particularly for tutorials, to refer to the reader/user. 
- “We” can be used to refer to Entando as a company or application.
- Do not mix “we” and “you” when writing tutorials.

### Page Components
**1. Lists**
- General guidelines:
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
  - Language understood by an interpreter (e.g. commands, variable assignments, field inputs).

**3. Links**
- Use links to explain related concepts or tools, instead of digressing from product information.
- Do not overuse external links because they will often change, leading to ‘link rot”. Periodically check that the external sites are maintained.
- Internal links should always be relative links.
- Never link to source code READMEs for instructions. Instead, restate source code information explicitly. 

**4. Images**
- Images should be included as needed to illustrate a concept or instruction.
- Image content should be limited to essential visual elements:
  - Images should be confined to the portion of a UI or component under discussion, such as an MFE graphic or menu. 
  - Page headers and extraneous elements should be omitted to alleviate the burden of image maintenance necessitated by updates.
- Images should not exceed 100kb to avoid noticeable latency in rendering. Use [www.tinypng.com](www.tinypng.com) to reduce file size while maintaining quality.
- Image size should not be hardcoded to avoid incorrect dimensions and overhead when updating.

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
 
## References

- [AIAA Effective Technical Writing Elements](https://www.aiaa.org/docs/default-source/uploadedfiles/career/career-center/technical-writing-park.pdf?sfvrsn=22882b88_0)
- [Mayfield Guide to Tech Writing from MIT](https://web.mit.edu/course/21/21.guide/home.htm)
  - [Audience](https://web.mit.edu/course/21/21.guide/audience.htm)
  - [Page format](https://web.mit.edu/course/21/21.guide/layout.htm)
  - [Numbering systems](https://web.mit.edu/course/21/21.guide/enumera.htm)
  - [Headings and subheadings](https://web.mit.edu/course/21/21.guide/headxsh.htm)
  - [Bibliography, notes, and references](https://web.mit.edu/course/21/21.guide/csxlr.htm)
  - [Graphics elements](https://web.mit.edu/course/21/21.guide/grfxfig.htm)
  - [Usage](https://web.mit.edu/course/21/21.guide/usage.htm)
- [Pragmatic Engineer Newsletter](https://newsletter.pragmaticengineer.com/p/becoming-a-better-writer)
- [The Elements of Style](https://en.wikipedia.org/wiki/The_Elements_of_Style)



