# landing-page Specification

## Purpose

The public marketing site for Nedra. It explains the product and funnels visitors toward the installation guide and source code, independent of the application's own domain, deployment and auth boundary.

## Requirements

### Requirement: Public reachability at nedra.zip

The landing page SHALL be reachable over HTTPS at `https://nedra.zip` and `https://www.nedra.zip`, served by infrastructure independent of `app.nedra.zip`'s application container.

#### Scenario: Visiting the apex domain
- **WHEN** a visitor requests `https://nedra.zip/`
- **THEN** the landing page loads successfully over HTTPS with a valid certificate
- **AND** the application at `app.nedra.zip` remains unaffected (same routing, same containers)

#### Scenario: Visiting the www subdomain
- **WHEN** a visitor requests `https://www.nedra.zip/`
- **THEN** the landing page loads successfully over HTTPS with a valid certificate

### Requirement: Product explanation content

The landing page SHALL present Nedra's value proposition, key capabilities and security model to a first-time visitor without requiring authentication.

#### Scenario: First-time visitor understands the product
- **WHEN** a visitor with no prior context opens the landing page
- **THEN** the page states what Nedra is (a self-hosted password manager) within the first visible section
- **AND** the page lists concrete capabilities (for example: vault, sharing/access control, browser extension, desktop app)
- **AND** the page explains the security model, including that the server is trusted, in plain language

### Requirement: Calls to action toward the app and source

The landing page SHALL provide direct calls to action to the installation guide and the public source repository. It SHALL NOT link to the owner's own installation.

#### Scenario: Visitor wants to use Nedra
- **WHEN** a visitor activates the primary call to action
- **THEN** they are taken to the quick-start section of the public repository

#### Scenario: Visitor wants to inspect the source
- **WHEN** a visitor activates the source-code link
- **THEN** they are taken to the public `WEBzaytsev/Nedra` GitHub repository

### Requirement: Responsive, accessible layout

The landing page SHALL remain usable and free of horizontal overflow across mobile, tablet and desktop viewport widths, and SHALL meet basic accessibility expectations (semantic headings, keyboard-reachable links, sufficient contrast for brand colors on their background).

#### Scenario: Narrow viewport
- **WHEN** the page is rendered at a mobile width (around 375px)
- **THEN** no element causes horizontal scrolling
- **AND** every call-to-action remains reachable and legible

#### Scenario: Keyboard navigation
- **WHEN** a visitor navigates the page using only the keyboard (Tab/Shift+Tab/Enter)
- **THEN** every interactive element (links, CTAs) receives a visible focus state and can be activated
