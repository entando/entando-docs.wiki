# Entando Style Guide

## General Writing Tenets

Value the reader’s time more than your own.

Justify product existence by demonstrating the value.

Tone should be author-agnostic. Each sentence must be factual with no bias, interpretations, speculation.

Language should be clear and concise. The goal is for content to be understandable and unambiguous using minimal and simplified language.

Eliminate non-essential, duplicate or introductory language.

Writing should be data-rich and precise. Descriptive writing should use quantifiable adjectives (e.g. maximum, majority). Quantities should be numeric and represented by a value/range, order of magnitude, or percentage.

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

**Structure**
- Organize the page with the following structure. Note: this is the recommended starting point, not a template. Add and remove sections as they are relevant.

  - Introduction
  - Installation
    - Prerequisites
    - Installation Steps
  - Application Details
  - Resources
    - Source Code


