# 📋 RUBRIC: Game Design Challenges

## 🔎 Grading Overview

All games will be evaluated using the **PLAYER Framework** as a player-centric lens. Each submission will be assessed on how well the game meets the needs and experiences of its intended player, including:

| PLAYER                       | Guiding Question                                                                                                                                               |
| ---------------------------- |----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **P: Player Identification** | Who is the game for, and do design choices match the player’s abilities, motivations, and preferences?                                                         |
| **L: Layered Interaction**   | How does the player interact with the game, and do the core mechanics function as intended?                                                                    |
| **A: Atmosphere**            | Where does the game take the player? Do visuals, audio, narrative, and level design create a coherent mood, sense of place, and immersive thematic experience? |
| **Y: Yielded Experience**    | What emerges from gameplay? Do player actions, choices, and system interactions produce meaningful outcomes and emergent gameplay?                             |
| **E: Engagement**            | Why is the player motivated to continue? Do rewards, pacing, challenge, and progression sustain interest?                                                      |
| **R: Relationships**         | Who or what influences the player? How do social interactions, narrative, or NPCs shape the experience?                                                        |

>[!NOTE]
> This framework ensures grading emphasizes the player’s experience, including both designed and emergent elements of gameplay, rather than focusing solely on technical implementation. 

---

# Grading Criteria by Course
Depending on the focus of each Game Design Challenge, different elements of the PLAYER Framework may carry more weight in the grading process. For example:

| **Course Subject**    | **PLAYER Framework Emphasis**                                           | **Notes**                                                                                                                                                                     |
|--------------------------|-------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Art**                  | **A: Atmosphere**                                                       | Focus on visual, audio, narrative, and UX cohesion to create tone, mood, and immersion.                                                                                       |
| **Programming / Systems** | **L: Layered Interaction**                                              | Emphasis on system functionality, code quality, modular design, and correct implementation of rules and game loop. Engagement may be referenced but is not the primary focus. |
| **Level Design**         | **A: Atmosphere** <br> **Y: Yielded Experience** <br> **E: Engagement** | Emphasis on how level and game systems create **meaningful cohesive player experiences**, pacing, challenge, and motivation                                                       |
| **Capstone** | All categories                                                          | Balanced evaluation across all PLAYER elements, with weighting adjusted based on course objectives.                                                                           |

---

# Detailed Grading Criteria

## P: Player Identification
_Who is the target player? Evaluates if the game aligns with age, experience, motivation, and player type._ 

#### Example Evidence
- Challenges and mechanics match are appropriate for the intended age/experience level (e.g., simple rules for younger players, more complex strategy for older players).

- The intended player experience (e.g., excitement, discovery, mastery) is evident during play. _[See Player Motivation Model](https://quanticfoundry.com/#iLightbox[b39ad34b5860b128436]/0)

---

## L: Layered Interaction
_How does the player interact with the game? Evaluates whether core systems, mechanics, and loops function correctly._

### Game Mechanics:
- Rules, procedures, and objectives implemented as specified.
- Core gameplay loop is clear: player actions produce feedback and system responses.
- Goals, scoring, and constraints function as designed.

### Game Functionality:  
- No actions or inputs cause the game to freeze or crash
- Player input and movement work as intended.
- Game state transitions (menu → gameplay → results) occur correctly.
- Timers, cooldowns, collisions, physics, and other systems behave consistently.                                       
- Scoring and win/loss conditions trigger correctly

### Code Quality:
- Methods clearly responsible for a single task (SRP)
- No nested if-statements beyond 2 levels
- Update loops or functions not cluttered with multiple unrelated tasks
- Separate methods for calculations or comparisons that return conditions
- Clear naming: nouns for classes, verbs for methods, questions for bools
- Encapsulation enforced (majority of variables private)
- Serialized fields with tooltips used for inspector-visible fields 

### Documentation & Commenting:
- Documentation comments at the top of each file/class
- All methods include `<summary>` and `<param>` tags when applicable
- Serialized fields include tooltips in the editor
- Comments for calculations, comparisons, or non-obvious logic

### Version Control:
- Regular commits with descriptive messages (“Added scoring system” vs. “stuff”)
- Separate branches for each feature or task *(e.g., `feature/player-controller`, `feature/movable-objects`, `feature/puzzle-logic`)*
- Merge completed feature branches into the **main branch** after testing and review.
- Commit history shows logical progression of work and incremental changes
- Use of tags, pull requests, or issue linking if applicable


### Implementation of Required Features:
- [See Project Brief](Home)


### Build / Deployment:
- Playable build submitted (preferably as a web build)
- Game uploaded to Itch.io and functions correctly in the browser
- Itch.io page includes a clear and accurate description of the game
- Thumbnail or cover image included on the Itch.io page
- All required assets included and loading correctly    

---

## A: Game Atmosphere
_Where does the game take the player? Evaluates the cohesion of world design, mood, tone, and immersion._ 

#### Example Evidence
- Player immersion is supported through coherent design, guiding attention and behavior subtly without breaking engagement.

### Visual Design:
- Art style, colors, and lighting consistently reinforce intended mood (e.g., dark & tense, bright & whimsical).
- Level design visually guides players and supports emotional immersion.
- UI elements are clear, readable, and complement the visual tone

### Narrative Design: 
- Story elements or dialogue reinforce intended emotions or themes.
- Narrative cues guide player understanding and actions.
- In-game text or flavor elements enrich immersion and context.

### Sound Design: 
- Music and sound effects match visual and narrative tone.
- Audio cues reinforce gameplay actions or important events.
- Sounds are consistent and do not distract from immersion.

### User Experience (UX) Design:
- Controls feel natural and intuitive.
- Feedback systems clearly indicate outcomes of actions
- UI presentation methods (diegetic, non-diegetic, spatial, or meta) are chosen intentionally to support immersion and clarity.

---

## Y: Yielded Experience
_What emerges from gameplay? Evaluates the outcomes of player actions, designed and emergent behaviors._

#### Example Evidence
- Player actions, feedback, and system responses occur in a coherent sequence (i.e. feedback loop)

### Gameplay:
- Playtest feedback demonstrates that challenges, choices, and consequences were implemented as intended.
- Player actions lead to meaningful outcomes aligned with design goals.
- Game pacing, difficulty, and reward structure provide an engaging experience.

### Gameplay Dynamics
- Game state or difficulty adapts meaningfully to player actions (e.g., dynamic enemy behavior, changing resource availability).
- Player strategies affect subsequent events or system responses.
- Cycles of action → feedback → adaptation are clear and consistent.

### Emergent Gameplay
- Players discover and use mechanics in ways not explicitly designed, without breaking the game.
- Creative solutions or strategies arise during playtests.
- Emergent behaviors enhance the depth, replayability, or engagement of the game.

### Feedback Loops (system-driven)
- A scoring system that ramps difficulty as skill improves (challenge → adaptation → reward).
- Resource regeneration or enemy behavior that encourages strategic patterns.
- Positive/negative loops built into mechanics that drive learning or mastery over time.


---

## E: Engagement
_Why does the player continue playing? Evaluates motivation, pacing, reward systems, and replayability._

### Player Motivation & Challenge
- Challenges are meaningful and scaled appropriately for the target player.
- Rewards, scoring, or progression systems provide a sense of achievement or mastery.

### Pacing & Flow
- Gameplay events, difficulty, and reward cycles maintain focus.
- Balance between action and downtime keeps sessions engaging.

### Replayability & Retention
- Multiple strategies encourage experimentation and return play.
- Clear feedback communicates progress, success, or failure.

### Feedback & Reinforcement (player-facing)
- Health bars, score pop-ups, or progress meters.
- Audio cues when a player succeeds or fails.
- UI highlights to show interaction outcomes or next objectives.
- Interaction flow supports immersion without breaking focus or player engagement

---

## R: Relationships
_Who or what influences the player? Evaluates social and narrative interactions._

### Social Interaction
- Cooperative, competitive, or team-based mechanics function as intended.
- Social dynamics encourage collaboration, strategy, or competition.
- Playtests show meaningful player-to-player interaction.

### Narrative & NPC Influence
- Story or character interactions influence player decisions or engagement.
- Narrative cues reinforce game themes or emotional impact.
- Elements that felt memorable or iconic beyond gameplay, such as characters, phrases, art, or mechanics)

### Emergent Social & Relationship Effects
- Unexpected interactions or alliances emerge naturally.
- Emergent social behavior enhances depth without breaking the system.