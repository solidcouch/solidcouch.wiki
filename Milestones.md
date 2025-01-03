# Milestones

## Timeline

2-week cycles, the timeline is tentative, except the date of 1.0.0 release


### 2025-01-09 v0.3

- [x] UX - Dark mode
- [ ] Safe joining community
  - [ ] inbox service
  - [ ] app integration (keep (and deprecate) the old append mechanism as a fallback)
- [ ] Safe leaving community
- [ ] UX - joining flow

### 2025-01-23 v0.4

- [ ] UX - onboarding flow
- [ ] UX - show errors when things fail
- [ ] UX - better design and looks

### 2025-02-06 v0.5

- [ ] UX - theming
- [ ] improving messages - follow client-to-client spec
- [ ] improving messages - UX
- [ ] internationalization

### 2025-02-20 v0.6

- [ ] references

### 2025-03-06 - v1.0.0-rc

### 2025-03-20 - v1.0.0

- safe joining and leaving
- improved user experience
- better messaging
- internationalization
- fix issues with some data being public (give choice)
- maybe references

## Technical tasks

1. Improving User Experience and Interface
   - Implement error reporting and user-friendly interactions.
   - Focus on UI/UX improvements to make the application intuitive and enjoyable.
   - Develop a themeable application to cater to diverse communities, including a dark mode.
1. Community Membership Management
   - Implement secure methods for joining the community, replacing the current unvalidated and unsafe member list appends. This requires a custom inbox service capable of authentication and validation.
   - Enable leaving the community, allowing members to do so independently without administrator intervention.
   - A dedicated application for overview, creating and managing of the community - administration of data about the community, and member list(s)
1. Safety Features
   - Member references sharing and discovery within a community
   - Reference sharing across communities
1. Decentralization and Resilience
   - Reduce reliance on a centralized member list by enabling distributed hosting and peer-to-peer updates to protect against single point of failure.
1. Internationalization (i18n)
   - Ensure the interface and user-generated content support multilingual functionality
   - interface - one of react i18n libraries
   - data - through RDF language tags.
1. Messaging Improvements
   - Align chat functionality with the Solid chat client-to-client specification, or explore alternative protocols like Matrix for messaging.
   - Improve UX
1. General Application Enhancements
   - [x] Up-to-date code, migrating from CRA to Vite and updating React. https://github.com/solidcouch/solidcouch/pull/125
   - Performance and bug fixes.
   - Enable progressive web app (PWA) functionality for better offline support.
1. Versioning
   - Define and implement a versioning system (e.g., x.x.x) to track releases and ensure compatibility across updates.
   - Display the version within the app.
   - Figure out how to handle incompatibilities between community instances using different major versions.
   - Set up and maintain a changelog to document changes and updates across versions.
1. Cross-Community Data Management
   - Generalize the application to allow users to:
     - Switch seamlessly between their communities.
     - Manage multiple communities membership in one place.
1. Email Notifications Service, geoindex, and libraries
   - Refactor and promote the email notifications system to make it reusable for other Solid-based applications.
   - Improve the repositories and libraries.
   - Publish new libraries based on the work, if relevant.
1. Documentation and Client-to-client specifications
   - document the functionality
   - create and publish (or contribute to) client-to-client specifications for Solid-based communities, data sharing, indexing, email notifications
   - publish data shapes that the project depends on, with SHEX or SHACL

Contribution to the Solid Ecosystem and Standards:

As part of this work, we will actively contribute back to the broader Solid and Linked Data communities by:

- Documenting issues with the Solid protocol and Solid servers, such as limitations with groups and scalability.
- Providing relevant use cases to the W3C Linked Web Storage Working Group.
- Sharing implementation insights, especially on:
  - Client-to-client specifications for Solid-based communities.
  - Resource sharing, email notifications, and geoindexing.

Timeline and Focus

The goal is to deliver the most critical functionality and better user experience before the next cycling season in the northern hemisphere, targeted for March 20, 2025:

- safe joining and leaving
- improved user experience
- better messaging
  Then: internationalization, references.
  Potential unforeseen challenges may emerge, to which project will need to adapt.
  Consider using Shape Up methodology for project management.

## Community

1. Hospitality Exchange Community & Members

We will promote and engage the hospitality exchange community by:

- Raising Awareness:
  - Posts on mainstream and alternative social media.
  - Word of mouth, promotional materials (e.g. stickers).
  - Presenting at gatherings, conferences, and other community events.
- Establishing Communication Channels:
  - Some of: Matrix channels, wiki, forum, blog for the SolidCouch project, and for Tired Bike community.
  - Supporting members e.g. with troubleshooting and onboarding.
  - Semi-regular online meetings for the community.
- Community Guidelines:
  - Creating and enforcing community guidelines for Tired Bike.
  - Publishing recommended guidelines for independent SolidCouch communities.
- Expanding Reach potentially:
  - Reaching out to other communities currently operating on platforms like Facebook, offering them tools and support to run independent instance.
  - Setting up new instances tailored to specific communities.

2. Existing and Potential Contributors

Follow recommendations from "The Art of Community" by Jono Bacon.

- Articulate the Vision:
  - Clearly define and publish the project’s mission, strategy, roadmap, and milestones.
- Outreach:
  - Reconnect with past contributors to hospitality exchange projects, inviting them to collaborate.
  - Promote the project at conferences, hackerspaces, and within the Solid community.
- Create a Welcoming Environment:
  - Publish guidelines for contribution, hold regular meetings, and conflict resolution processes.
  - Establish ways for contributors to get involved, providing support.

3. Solid Community and Specification Bodies

   Engaging with the Solid ecosystem:

- Feedback:
  - Share implementation experience and feedback with the Solid community to improve the protocol.
  - Participate in Solid forums, Matrix channels, Solid Practitioners, conferences (e.g., Solid Symposium, Solid World).
- Promote published libraries among Solid developers.
- Standardization:
  - Provide relevant use cases to the W3C Linked Web Storage Working Group, which is advancing standards for Solid.
- Client-to-client specifications:
  - Document, publish, and promote client-to-client specification for this use case, to enhance interoperability.
