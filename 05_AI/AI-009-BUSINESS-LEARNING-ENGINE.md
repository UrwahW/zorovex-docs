# AI-009 — Business Learning Engine

**Status:** Approved Architecture  
**Priority:** Post LAUNCH-001 (Can be implemented immediately without affecting production systems)  
**Owner:** Chief Architecture  
**Type:** New Bounded Context

---

# Vision

The Business Learning Engine is one of Zorovex's core differentiators.

Unlike traditional CRMs that only record customer interactions, Zorovex continuously learns from customer conversations and transforms them into actionable business intelligence.

The Business Learning Engine observes conversations, detects patterns, identifies opportunities, and recommends improvements that help businesses grow.

It is an observer only.

It never participates in runtime execution.

It never changes workflows.

It never blocks conversations.

It continuously analyzes completed conversations and produces recommendations for the business owner.

---

# Core Principles

## Deterministic First

Business Learning does not make runtime decisions.

The AI Runtime remains deterministic.

The Learning Engine operates after conversations finish.

---

## Observer Pattern

The Learning Engine observes events.

It never owns execution.

```
Conversation

↓

AI Runtime

↓

Workflow

↓

Conversation Completed

↓

Business Learning Engine

↓

Insights

↓

Recommendations
```

---

## No Runtime Coupling

Business Learning must never be coupled to:

- AI Runtime
- Workflow Engine
- Booking Engine
- CRM
- Conversation Intelligence
- Business Brain
- BI Platform

It consumes events only.

---

## Recommendation Only

The Learning Engine never changes:

- CRM
- Business Brain
- Catalog
- Pricing
- Workflows
- Policies

Instead it generates recommendations requiring owner approval.

---

# Architectural Rules

## DO NOT MODIFY

The following systems are production-ready and must be treated as read-only.

- AI Runtime
- Booking Workflow
- Workflow Engine
- CRM
- Business Brain
- Conversation Intelligence
- BI Platform
- Runtime Inspector
- Conversation Memory
- Customer Memory
- Dialogue State
- Existing APIs
- Existing Frontend Pages
- Existing Database Tables

Only add a minimal event publication if absolutely necessary.

---

# New Bounded Context

Create a completely new backend domain.

```
backend/app/services/business_learning/
```

Example structure:

```
business_learning/

    orchestrator.rb

    learning_pipeline.rb

    conversation_analyzer.rb

    insight_extractor.rb

    trend_detector.rb

    objection_detector.rb

    faq_detector.rb

    unmet_demand_detector.rb

    pricing_detector.rb

    competitor_detector.rb

    sentiment_analyzer.rb

    staff_feedback_detector.rb

    knowledge_gap_detector.rb

    business_growth_analyzer.rb

    recommendation_engine.rb

    catalog_recommendation_engine.rb

    workflow_recommendation_engine.rb

    policy_recommendation_engine.rb

    marketing_recommendation_engine.rb

    scheduling_recommendation_engine.rb

    summary_generator.rb
```

This module must remain completely isolated.

---

# Event Driven Architecture

The engine runs asynchronously.

```
Conversation Completed

↓

Publish Event

↓

Business Learning Queue

↓

Analyzer

↓

Insights

↓

Recommendations

↓

Storage
```

Never execute inside the request-response cycle.

---

# New Database Tables

Create new tables only.

Examples:

- business_learning_events
- business_learning_insights
- business_learning_patterns
- business_learning_recommendations
- business_learning_trends
- business_learning_opportunities
- business_learning_reports
- business_learning_feedback
- business_learning_actions
- business_learning_clusters

Never modify existing conversation or CRM tables.

---

# Learning Categories

## Customer Demand

- Requested services not offered
- Popular services
- Seasonal demand
- Time-based demand
- Premium demand
- Budget demand
- Package requests

---

## Customer Behaviour

- Booking hesitation
- Lost bookings
- Cancellation reasons
- Reschedule trends
- Conversation abandonment
- Repeat customer behaviour
- Workflow confusion

---

## Customer Questions

- Frequently asked questions
- Missing policies
- Missing information
- Repeated clarifications
- Knowledge gaps

---

## Pricing

- Too expensive
- Discount requests
- Price comparisons
- Value objections
- Package requests

---

## Staff

- Positive feedback
- Negative feedback
- Frequently requested staff
- Staff complaints
- Wait time complaints

---

## Competitors

- Competitor mentions
- Lost business reasons
- Competitor strengths
- Competitor weaknesses

---

## Business Opportunities

- Missing services
- New packages
- Upsells
- Cross-sells
- Membership opportunities
- Loyalty opportunities
- Seasonal opportunities

---

## Marketing

- Campaign suggestions
- Trending keywords
- Local demand
- Popular services
- Advertisement recommendations

---

## Operations

- Staffing recommendations
- Peak hours
- Slow hours
- Capacity bottlenecks
- Scheduling bottlenecks
- Opening hour recommendations

---

# AI Output Requirements

Every insight must include:

- Confidence
- Supporting evidence
- Mention count
- Trend
- Category
- Priority
- Business impact
- Suggested action

Every recommendation must be evidence-backed.

No hallucinated facts.

---

# Business Brain Integration

Never update Business Brain automatically.

Generate suggestions only.

Examples:

- Suggested FAQ
- Suggested Policy
- Suggested Brain Item
- Suggested Catalog Item
- Suggested Workflow
- Suggested Pricing Note
- Suggested Marketing Copy
- Suggested Staff Training

Owner approval is always required.

---

# New Workspace

Create a completely new workspace.

Do not modify:

- Analytics
- BI
- AI Studio

Create:

Business Learning

Sections:

- Overview
- Insights
- Opportunities
- Knowledge Gaps
- Recommendations
- Customer Behaviour
- Demand Trends
- Marketing
- Competitor Signals
- Reports

Each recommendation supports:

- Approve
- Dismiss
- Snooze

---

# Deliverables

Implementation must include:

- Architecture
- Database Schema
- Queue Architecture
- Event Flow
- Models
- Services
- APIs
- Jobs
- Frontend Workspace
- Integration Points

Finally provide confirmation that existing production systems remained untouched except for the optional conversation-completed event publication.

---

# Long-Term Vision

The Business Learning Engine is the missing layer that transforms Zorovex from an AI receptionist into an AI Business Operating System.

The AI Runtime serves customers.

The Business Learning Engine learns from customers.

Together they enable businesses to continuously improve over time without disrupting production workflows.