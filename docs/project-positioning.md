# VideoLearningCompanionMesh — Project Positioning and Repository Metadata

This document records the proposed product position and public discovery metadata for VideoLearningCompanionMesh. Keep it aligned with the [README](../README.md) and [product-readiness decision](PRODUCT-READINESS.md).

## One-sentence description

VideoLearningCompanionMesh is a proposed video-based learning companion helping learners understand instructional content through contextual questions, explanations, annotations, progress tracking, and adaptive study prompts.

**Maturity:** candidate concept; product implementation and release are deferred. The repository is an engineering foundation, not a functioning video-learning or assessment service.

**Naming status:** VideoLearningCompanionMesh is provisional and not legally or commercially cleared. Naming clearance is a readiness gate.

## The problem space

Learners may need help connecting instructional video content to questions, explanations, annotations, and follow-up study. Educators may need visibility into learner questions and progress while preserving pedagogical control and assessment validity.

A useful companion must ground explanations in authorized source content and make references to video timestamps inspectable. It must not infer mastery from viewing activity or present generated explanations as validated learning outcomes.

The first age group, content categories, buyer, and validated learning workflow remain undecided.

## Proposed capability

Subject to learner, educator, and content-owner evidence, the concept may support:
- Contextual questions and explanations grounded in specific video segments.
- Annotations and timestamp-linked references to source material.
- Progress tracking and adaptive study prompts.
- Learner review and educator-controlled learning activities.
- Feedback and learning-gap reflection based on validated evidence.

These are proposed workflow areas, not shipped capabilities. The pedagogical model and first measurable learning outcome must be validated rather than inferred.

## Content rights and media-processing boundaries

Each video and associated transcript/metadata requires verified rights to ingest, process, transcribe, summarize, quote, annotate, and retain. Source attribution and timestamp provenance must be preserved.

Media ingest, transcoding, and clip extraction remain within the Video-Service boundary. Any integration requires versioned contracts and explicit ownership; do not duplicate that pipeline.

## Learner privacy, accessibility, and academic integrity

Learner accounts, viewing history, questions, transcripts, voice, and assessment data require privacy/security controls, consent, tenant isolation, retention/deletion, and access governance. Define the age group and safeguards appropriate to minors if they are in scope.

Accessibility requirements include captions, transcripts, keyboard navigation, and support for diverse learning needs. Educators retain authority over learning activities and consequential assessment decisions.

## Intended audience

Candidate users may include learners, instructors, teaching teams, and educational-content providers. These are exploratory audiences, not confirmed customers or validated buyers.

The target age group, institution type, content rights model, language coverage, and first learning workflow require direct validation.

## What VideoLearningCompanionMesh is not

- Not a currently operating video-learning service.
- Not a rights-clearance service for video or transcript content.
- Not a replacement for Video-Service media processing.
- Not a validated mastery or high-stakes assessment system.
- Not proof of learning gains from viewing activity.
- Not a substitute for educator judgment or accessibility accommodations.
- Not a finalized or cleared product brand.

## Readiness gates

Implementation remains **DEFER** until:
1. Named accountable owner and validated learner/instructor/buyer workflows.
2. Defined age group and appropriate safeguards for minors if in scope.
3. Rights for ingest, processing, transcription, summarization, quoting, annotation, and retention of video/transcript/metadata.
4. Versioned Video-Service contracts and clear separation from media ingest/transcoding/clip extraction.
5. Pedagogical model, learning outcomes, annotation/question workflow, and educator controls.
6. Privacy/security for accounts, viewing history, questions, transcripts, voice, and assessment data; consent, tenant isolation, retention/deletion.
7. Accessibility: captions, transcripts, keyboard navigation, and diverse learning needs.
8. Content-grounded explanation/question evaluation with timestamp citations, hallucination/error handling, and human review.
9. Reproducible learning-outcome evaluation, non-overlap analysis, approved distribution/support model, and naming clearance.

## Deferred decisions

Do not infer the following from the repository name or engineering scaffold:
- Primary buyer, age group, learner segment, and first workflow.
- Content categories, video/transcript rights, and source providers.
- Pedagogical model, learning outcomes, and question/annotation semantics.
- Supported languages and accessibility/accommodation requirements.
- Video-Service integration contracts and media-processing responsibilities.
- Privacy, consent, retention, and institutional governance.
- Distribution, support, and final brand.

## Recommended GitHub About metadata

### Description

Proposed description:

> Video-based learning companion concept for contextual questions, timestamped explanations, annotations, and study prompts.

This describes the proposed scope only; it must not imply that video processing or learning workflows are implemented.

### Website

Do not set a separate website until a dedicated, maintained product documentation site or demo exists.

### Topics

Suggested topics after product and naming validation:
- `video-learning`
- `education-technology`
- `instructional-videos`
- `learning-companion`
- `contextual-learning`
- `educator-tools`
- `accessibility`

Avoid tags implying validated learning gains or rights-cleared content.

## Public messaging

**Short:** A proposed companion for learning from instructional videos.

**Medium:** VideoLearningCompanionMesh explores timestamp-grounded questions, explanations, annotations, and study prompts while preserving content rights, learner privacy, accessibility, and educator control.

**Technical differentiator to validate:** Linking generated learning support to authorized video timestamps may improve source traceability and educator review. This remains a hypothesis until validated content rights, explanation quality, and learning-outcome evidence exist.

## Evidence required for stronger claims

Do not claim learning gains, mastery validity, educational accuracy, content rights clearance, production media processing, institutional approval, or customer adoption without corresponding evidence. Content rights, timestamp citations, privacy, accessibility, human review, and reproducible learning-outcome evaluation are prerequisites.
