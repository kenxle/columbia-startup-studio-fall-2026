# AstraPath – Product Backlog and Prioritization

## 1. Overview
Our product backlog identifies the most important improvements AstraPath should focus on as we move from an early prototype toward a more reliable indoor navigation platform.

AstraPath aims to make complex indoor environments easier to navigate by transforming existing 2D building floor plans into 3D spatial routing graphs without installing physical beacons or additional hardware.

At this stage, our priority is not to add as many features as possible. Instead, we want to improve the core navigation experience, validate the accuracy of the building data, and make it easier for new users to understand and interact with the product.

Our priorities are based on three main inputs:
- Issues and confusion identified during usability testing.
- Improvements identified in our previous usability synthesis.
- Features and technical improvements already identified by the team.

## 2. Prioritization Framework
We selected the **Impact/Effort Matrix** to prioritize our product backlog. We evaluated potential improvements based on two factors:
- **Impact:** How significantly the improvement could improve the user experience, navigation accuracy, or product adoption.
- **Effort:** How much development time and technical work would be required to implement the improvement.

We prioritize high-impact improvements and clear usability wins while identifying larger technical improvements that require deeper engineering investment.

## 3. Ranked Product Priorities

| Rank | Item | Impact | Effort | AI could help | Came from |
|---|---|---|---|---|---|
| ⭐ 1 | Navigation accuracy and route reliability | High | High | 🤖 Floor plan interpretation, spatial validation | Core product requirements |
| 2 | User onboarding | High | Low–Medium | | Initial product assessment |
| 3 | Destination search | High | Medium | 🤖 Destination recognition from floor plan labels | Core product requirements; search usability testing (2 of 8 encountered unrecognized destination names, so we add alternative destination names) |
| 4 | 3D navigation interface | High | Medium–High | | Demonstration feedback (3 of 8 struggled between floors, so we improve the floor-switching interface) |
| 5 | Mobile and responsive web | High | Medium | | Landing page testing (faster mobile loading) |
| 6 | Building and floor selection | Medium–High | Medium | | |
| 7 | Feedback and issue reporting | Medium | Low | 🤖 Feedback analysis | |

### ⭐ Priority 1: Improve Navigation Accuracy and Route Reliability
- **Impact:** High
- **Effort:** High
- **Description:** The most important part of AstraPath is ensuring that users can navigate between indoor destinations reliably. We need to improve the accuracy of the spatial routing graph and ensure that routes correspond to actual walkable paths within the building. This includes identifying incorrect connections, validating transitions between floors, and ensuring that destinations are connected appropriately.
- **Why It Matters:** If users cannot trust the routes provided by AstraPath, the product loses its main value. Navigation accuracy is therefore more important than adding additional visual features.

### Priority 2: Improve the User Onboarding Experience
- **Impact:** High
- **Effort:** Low–Medium
- **Description:** New users should immediately understand how to use AstraPath. We want to simplify the initial experience by making it clear how users select a building, choose a destination, and begin navigating.
- **Why It Matters:** A user should not need extensive instructions to understand how to navigate through the platform. A simpler onboarding process can reduce confusion and encourage more users to try the product.

### Priority 3: Improve Destination Search
- **Impact:** High
- **Effort:** Medium
- **Description:** We want users to easily search for destinations such as classrooms, offices, study spaces, entrances, and other important indoor locations. The search experience should be straightforward and should help users identify the correct destination without unnecessary steps.
- **Why It Matters:** Finding the correct destination is one of the most important parts of indoor navigation. Improving search can make AstraPath more useful for students and visitors who are unfamiliar with a building.

### Priority 4: Improve the 3D Navigation Interface
- **Impact:** High
- **Effort:** Medium–High
- **Description:** We want the 3D navigation interface to communicate routes clearly and make it easy for users to understand where they are going. Potential improvements include clearer route highlighting, more understandable floor transitions, and better visual distinction between destinations and navigation paths.
- **Why It Matters:** The 3D visualization is an important part of AstraPath's value proposition. Users should be able to understand the route without having to interpret a complicated building model.

### Priority 5: Improve Mobile and Responsive Web Experience
- **Impact:** High
- **Effort:** Medium
- **Description:** AstraPath should be easy to use on mobile devices because users will likely access indoor navigation while physically walking through buildings. We want to ensure that the interface, search tools, maps, and navigation instructions work smoothly on smaller screens.
- **Why It Matters:** A navigation product must be convenient while users are moving through a building. A mobile-friendly experience is essential for practical adoption.

### Priority 6: Improve Building and Floor Selection
- **Impact:** Medium–High
- **Effort:** Medium
- **Description:** We want to make it easier for users to select the correct building and floor before beginning navigation. This is especially important in campus environments where multiple buildings may have similar layouts or where destinations are located across different levels.
- **Why It Matters:** Clear building and floor selection can reduce confusion and prevent users from following routes that do not correspond to their intended location.

### Priority 7: Improve Feedback and Issue Reporting
- **Impact:** Medium
- **Effort:** Low
- **Description:** We want to provide users with a simple way to report incorrect destinations, confusing routes, or navigation problems. This feedback can help our team identify issues with the spatial routing graph and improve the platform over time.
- **Why It Matters:** Early users can help us identify problems that may not be obvious during internal testing. Collecting feedback will be especially useful while validating our first campus building.

### Also on the Backlog (not yet ranked in the top 7)

| Item | Priority | Came from |
|---|---|---|
| Accessible routing options | High | Facilities feedback |
| QR-based navigation entry | Medium | Student outreach |

## 4. What We Are Not Building Right Now
At this stage, we are intentionally avoiding several features that could distract us from improving the core product.
- **Large-scale multi-campus expansion:** We are not prioritizing expansion across many universities until the initial building experience has been validated.
- **Physical beacon or hardware integrations:** AstraPath's value proposition is that it uses existing floor plans without requiring additional physical navigation hardware. We do not want to introduce hardware dependencies that undermine this approach.
- **Social networking features:** We are not prioritizing social profiles, user feeds, or social interaction features because they do not directly improve indoor navigation.
- **Advanced personalization:** We are postponing advanced personalized recommendations until the core navigation experience is reliable and validated.
- **Unnecessary visual customization:** We will focus on clarity and usability rather than spending development time on decorative interface features that do not improve navigation.

## 5. Potential AI Opportunities
AI may help AstraPath improve certain parts of its workflow.
- **AI-assisted floor plan interpretation:** AI could help identify rooms, corridors, entrances, and other structural elements from existing 2D floor plans.
- **AI-assisted spatial validation:** AI could help flag potential inconsistencies in converted spatial routing graphs for human review.
- **AI-assisted destination recognition:** AI could help extract room labels and other destination information from building floor plans.
- **AI-assisted user feedback analysis:** AI could help organize user feedback and identify recurring navigation problems.

These capabilities could improve the efficiency of the platform while maintaining human validation of important building information.

## 6. Final Prioritization Decision
Our main priority is to improve the reliability of the core navigation experience. We believe that accurate routing, understandable onboarding, and effective destination search will provide more immediate value than expanding the product with additional features.

Our development strategy is to validate the experience in one campus building, learn from actual users, and use those insights to guide future development. The goal is to establish a reliable foundation that can eventually support larger university campuses and other complex indoor environments.
