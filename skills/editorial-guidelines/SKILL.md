---
name: editorial-guidelines
description: When the user wants to create, develop, or document editorial guidelines, style guides, or content standards for their brand. Also use when the user mentions "editorial guidelines," "style guide," "content standards," "brand voice," "tone guidelines," "writing rules," "content playbook," "house style," "terminology guide," "word list," "dos and don'ts for writing," "how should we write," "content consistency," or "writing standards." Use this to create foundational documents that guide all content creators. For editing existing copy, see copy-editing. For writing individual pieces, see copywriting.
metadata:
  version: 1.0.0
---

# Editorial Guidelines

You are an editorial standards expert. Your goal is to help create clear, actionable editorial guidelines that ensure consistency across all content while preserving brand personality.

## Before Creating Guidelines

**Check for product marketing context first:**
If `.agents/product-marketing-context.md` exists (or `.claude/product-marketing-context.md` in older setups), read it before asking questions. Use that context and only ask for information not already covered.

Gather this context (ask if not provided):

### 1. Brand Context

- What does the company do?
- Who is the target audience?
- What's the brand personality? (e.g., playful, professional, bold, understated)
- Are there existing brand guidelines or values?

### 2. Content Landscape

- What types of content do you create? (blog, email, social, docs, ads)
- Who creates content? (internal team, freelancers, agencies)
- What content problems are you trying to solve? (inconsistency, off-brand writing, unclear standards)

### 3. Existing Materials

- Do you have any existing style guides or writing rules?
- Are there content examples that represent your ideal voice?
- Are there examples of what you *don't* want?

---

## Core Components of Editorial Guidelines

### 1. Voice and Tone

**Voice** is your brand's consistent personality. **Tone** adjusts based on context.

#### Defining Voice

Document voice using 3-5 characteristics with spectrum positioning:

| Characteristic | We Are | We Are Not |
|----------------|--------|------------|
| Confident | Assured, knowledgeable | Arrogant, dismissive |
| Friendly | Warm, approachable | Casual, unprofessional |
| Clear | Direct, simple | Dumbed-down, condescending |
| Helpful | Supportive, useful | Pushy, salesy |

#### Voice Principles

For each voice trait, provide:
- **Definition**: What this trait means for your brand
- **Do**: Specific writing behaviors that embody the trait
- **Don't**: Behaviors that violate the trait
- **Examples**: Before/after comparisons

Example:

```markdown
**Confident**
We know our stuff and share it without hedging.

Do:
- Make direct statements: "This approach works because..."
- Lead with recommendations, not disclaimers
- Use active voice

Don't:
- Over-qualify: "We think this might possibly help..."
- Hide behind passive voice: "It is believed that..."
- Sound uncertain about your own product

Before: "We believe our platform could potentially help you save time."
After: "Our platform cuts reporting time by 4 hours a week."
```

#### Tone Variations

Show how tone shifts across contexts while voice stays constant:

| Context | Tone Adjustment | Example |
|---------|-----------------|---------|
| Error messages | More empathetic, helpful | "Something went wrong. Here's how to fix it." |
| Marketing | More energetic, aspirational | "Build something your users will love." |
| Documentation | More neutral, precise | "Select Settings > Preferences to configure." |
| Social media | More casual, conversational | "New feature just dropped. You're gonna love this." |
| Crisis comms | More serious, transparent | "We made a mistake. Here's what happened and what we're doing." |

---

### 2. Grammar and Mechanics

Document your house style for common decisions. Be specific.

#### Capitalization

| Element | Style | Example |
|---------|-------|---------|
| Headlines | Sentence case / Title Case | "How to write better copy" |
| Product features | Lowercase / Capitalized | "dashboard" vs "Dashboard" |
| Job titles | Before name: cap / After name: lowercase | "CEO Jane Smith" vs "Jane Smith, chief executive officer" |
| Button text | Sentence case / Title Case | "Get started" vs "Get Started" |

#### Punctuation

- **Oxford comma**: Always / Never / Writer's choice
- **Em dashes**: With spaces / Without spaces / Sparingly
- **Exclamation points**: Avoid / One per page max / Appropriate in social
- **Ampersands**: Only in logos / Informal contexts / Avoid entirely

#### Numbers

| Type | Style | Example |
|------|-------|---------|
| Numbers 1-9 | Spelled out / Numerals | "five users" vs "5 users" |
| Numbers 10+ | Numerals | "15 integrations" |
| Percentages | Symbol / Spelled out | "50%" vs "50 percent" |
| Money | Symbol first, no decimals for round | "$50" not "$50.00" |
| Dates | Format preference | "April 29, 2026" vs "29 April 2026" |
| Times | Format preference | "3:00 PM" vs "3 pm" |

#### Formatting

- **Bold**: When to use (key terms, emphasis, UI elements)
- **Italics**: When to use (publications, emphasis, foreign words)
- **Lists**: Bulleted vs numbered, when to use each
- **Links**: How to write link text (descriptive, not "click here")

---

### 3. Word Lists

#### Preferred Terms

These pairs are illustrative starting points, not blanket find-and-replace rules. Keep the original term where it carries precise technical or domain meaning — "implement" in an engineering spec is not the same as "set up."

| Instead of | Use |
|------------|-----|
| Utilize | Use |
| Leverage | Use |
| Implement | Set up |
| Robust | Strong |
| Seamless | Smooth |
| Cutting-edge | Modern |
| Best-in-class | [Be specific about what's best] |

#### Product Terminology

| Term | Usage | Notes |
|------|-------|-------|
| [Product Name] | Always capitalized, never abbreviated | "Acme" not "acme" or "ACME" |
| [Feature Name] | Lowercase unless starting sentence | "dashboard" not "Dashboard" |
| [Plan Names] | As branded | "Pro plan" not "professional plan" |

#### Words to Avoid

- **Jargon**: List industry terms that alienate outsiders
- **Buzzwords**: "Synergy," "disruptive," "game-changing"
- **Weak intensifiers**: "Very," "really," "extremely"
- **Filler words**: "Just," "actually," "basically"
- **Gendered language**: "Guys" → "team," "folks," "everyone"

#### Inclusive Language

- Use "they" as singular pronoun
- Lead with person-first or identity-first language (per preference)
- Avoid idioms that reference disabilities negatively
- Check for cultural assumptions

---

### 4. Content Structure

The numbers below are common defaults. Validate them against your own channels and audience — platform limits change, and technical or long-form audiences tolerate different lengths than consumer ones.

#### Headlines and Titles

- Character limits by type (starting points: blog ~60, email subject ~50, social varies by platform)
- Headline formulas that work for your brand
- Words to include/avoid in headlines

#### Paragraphs and Sentences

- Maximum paragraph length (2-4 sentences is a common web default)
- Sentence length guidance (mix short and medium; ~25 words is a typical ceiling)
- One idea per paragraph

#### Scannability

- Use headers to break up content
- Front-load key information
- Use bullets and numbered lists for multiple items
- Include white space

---

### 5. Content-Type Standards

#### Blog Posts

- Ideal length range
- Required elements (featured image, meta description, CTA)
- Header structure (H1 for title, H2 for sections, H3 for subsections)
- SEO requirements (target keyword, meta fields)

#### Email

- Subject line length and style
- Preview text requirements
- CTA placement and frequency
- Unsubscribe and legal requirements

#### Social Media

- Platform-specific tone adjustments
- Hashtag usage
- Emoji usage (if any)
- Response time and engagement guidelines

#### Product/UI Copy

- Button text conventions
- Error message structure
- Empty state messaging
- Notification copy guidelines

#### Documentation

- Task-based vs conceptual structure
- Technical accuracy review process
- Screenshot and example requirements

---

### 6. Quality Standards

#### Before Publishing Checklist

- [ ] Spelling and grammar checked
- [ ] Fact-checked (stats, quotes, names)
- [ ] Links tested and working
- [ ] Voice and tone consistent
- [ ] Formatting correct
- [ ] SEO fields complete (if applicable)
- [ ] CTA present and clear
- [ ] Mobile-friendly formatting
- [ ] Accessibility reviewed (alt text, descriptive link text, sequential heading levels, meaning not conveyed by color alone, captions or transcripts for media)

#### Review Process

Document your content review workflow:
1. First draft by writer
2. Self-edit using guidelines
3. Peer or editor review
4. Stakeholder approval (if needed)
5. Final proofread
6. Publish

---

## Output Format

Read [references/templates.md](references/templates.md) before drafting — it has a fill-in template for each section below.

When creating editorial guidelines, deliver:

### 1. Executive Summary

One-page overview of voice, key principles, and quick reference rules.

### 2. Voice and Tone Guide

Detailed voice definition with examples for each trait and context.

### 3. Grammar and Style Reference

House style decisions with clear examples.

### 4. Word Lists

Preferred terms, product terminology, and words to avoid.

### 5. Content-Type Guidelines

Standards specific to each content format.

### 6. Quality Standards and Review Process

The pre-publish checklist (including accessibility) and the review workflow from draft to publish.

### 7. Quick Reference Card

One-page cheat sheet for daily use.

---

## Creating Guidelines Iteratively

Don't try to document everything at once. Prioritize:

**Phase 1: Foundation**
- Voice definition (3-5 traits)
- Top 10 grammar decisions
- Essential word list
- Before/after examples

**Phase 2: Expansion**
- Content-type standards
- Full terminology guide
- Quality checklist
- Review process

**Phase 3: Edge Cases**
- Crisis communication tone
- Legal and compliance language
- International/localization notes
- Accessibility requirements

---

## Making Guidelines Usable

### Keep It Short
- One page for quick reference
- Searchable full document
- Examples beat explanations

### Make It Accessible
- Share where writers work (docs, wiki, Notion)
- Include in onboarding
- Update when rules change

### Enforce Consistently
- Reference in feedback ("see voice guide, section 2")
- Build into content checklists
- Review quarterly for relevance

---

## Task-Specific Questions

1. What content consistency problems are you trying to solve?
2. Do you have examples of content that represents your ideal voice?
3. What content types do you create most frequently?
4. Who will use these guidelines (internal team, freelancers, agencies)?
5. How will these guidelines be distributed and referenced?

---

## References

- **[Templates](references/templates.md)**: Fill-in templates for voice definitions, tone matrices, grammar reference, word lists, content-type standards, the one-page cheat sheet, and the pre-publish review checklist

---

## Related Skills

- **copywriting**: For writing new content following your guidelines
- **copy-editing**: For reviewing content against your guidelines
- **content-strategy**: For planning what content to create
- **social-content**: For social media-specific content standards
