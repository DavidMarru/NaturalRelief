# HerbWell - Project Specification

> Interactive herbal remedy app with 3D body selection

---

## The Concept

Users interact with a 3D human body model to select where they're experiencing discomfort or symptoms. The app then suggests natural herbs, teas, and remedies that may help.

**Target Users**: Health-conscious people interested in natural remedies, herbal teas, holistic wellness

---

## Core User Flow

```
1. User lands on app
2. Sees 3D human body model (can rotate/zoom)
3. Clicks on body part (e.g., head, stomach, joints)
4. Selects specific symptom from that area
5. App shows recommended herbs/remedies
6. User can view herb details, preparation methods, etc.
7. Optional: Save favourites, track what works for them
```

---

## Feature Breakdown

### MVP (Phase 1) - Portfolio Ready
- [ ] Interactive 3D body model with clickable zones
- [ ] Body part selection (head, chest, stomach, back, arms, legs, etc.)
- [ ] Symptom selection per body part
- [ ] Herb/remedy database with details
- [ ] Search herbs by name
- [ ] Responsive design (works on mobile - touch interactions)
- [ ] Clean, calming UI (wellness aesthetic)

### Phase 2 - Enhanced
- [ ] User accounts (save favourites, history)
- [ ] "What's in my cupboard" - input herbs you have, get remedy suggestions
- [ ] Herb combinations / tea blend recipes
- [ ] Preparation guides (how to brew, dosage)
- [ ] Filter by: availability in UK, ease of preparation

### Phase 3 - Advanced
- [ ] User reviews/ratings on remedies
- [ ] "Symptom diary" - track symptoms and what helped
- [ ] Community features
- [ ] API for other apps to use

---

## 3D Body Model - Options

### Option A: Fiverr Custom Model
**Pros**: Unique, exactly what you want, you own it
**Cons**: Cost, need to find right artist, communication
**What to ask for**:
- Low-poly stylised human (not realistic - cleaner look)
- Segmented mesh (each body part separate for clicking)
- GLB/GLTF format (works with Three.js)
- Both male and female? Or neutral/abstract?

### Option B: Existing 3D Assets
- Sketchfab has free/paid body models
- Could modify existing model
- Faster but less unique

### Option C: 2D Interactive Alternative
- SVG body illustration with clickable hotspots
- Easier to build, still impressive
- Could be MVP then upgrade to 3D later

**Recommendation**: Start with 2D SVG for MVP, commission 3D model in parallel, upgrade when ready

---

## Data Structure

### Body Parts
```
- id
- name (e.g., "Head", "Stomach")
- display_name
- 3d_zone_id (links to model)
- related_symptoms[]
```

### Symptoms
```
- id
- name (e.g., "Headache", "Bloating")
- body_part_id
- description
- severity_options (mild, moderate, severe)
```

### Herbs
```
- id
- common_name (e.g., "Chamomile")
- scientific_name
- description
- benefits[]
- preparation_methods[]
- warnings/contraindications
- image_url
- availability_uk (easy/moderate/specialist)
```

### Remedies
```
- id
- name (e.g., "Chamomile Tea for Headaches")
- herbs[] (can be multiple)
- symptoms[] (what it helps)
- preparation_instructions
- dosage_guidance
- source/reference
```

---

## Tech Stack

| Layer | Choice | Why |
|-------|--------|-----|
| **Frontend** | React + TypeScript | Industry standard |
| **3D Rendering** | React Three Fiber (Three.js) | Best React integration for 3D |
| **Styling** | Tailwind CSS | Fast, utility-first |
| **State** | Zustand or React Query | Simpler than Redux |
| **Backend** | Node.js + Express | Familiar JS ecosystem |
| **Database** | PostgreSQL | Relational data fits well |
| **ORM** | Prisma | Great DX, type-safe |
| **Auth** | NextAuth or Passport.js | If adding accounts |
| **Hosting** | Vercel + Railway/Supabase | Free tiers available |

---

## UI/UX Direction

**Aesthetic**: Calm, natural, trustworthy
- Colour palette: Greens, earth tones, soft whites
- Typography: Clean, readable (wellness apps often use serif for headings)
- Imagery: Botanical illustrations, herb photography
- Feel: Like a modern apothecary, not clinical

**Inspiration to research**:
- Wellness apps (Calm, Headspace - for calmness)
- Botanical/plant apps
- Modern health apps

---

## Content / Data Sources

**Important**: Health information needs to be accurate and include disclaimers

Sources for herb data:
- NHS herbal medicine guidance
- NICE guidelines (where available)
- Reputable herbalism resources
- Academic sources (PubMed for studies)

**Disclaimer needed**: "This app is for informational purposes only. Not medical advice. Consult a healthcare professional before using herbal remedies, especially if pregnant, nursing, or on medication."

---

## Questions to Decide

1. **2D or 3D first?** Start with 2D SVG and upgrade, or wait for 3D model?

2. **Gender options?** Male/female body models, or abstract/neutral figure?

3. **Scope of herbs?** Start with common UK-available herbs (20-30) or broader?

4. **User accounts in MVP?** Or add later?

5. **Name?** HerbWell, NaturalRelief, BodyHerbs, HerbMap...?

6. **Fiverr budget?** For the 3D model

---

## Immediate Next Steps

1. **Decide on MVP scope** (answer questions above)
2. **Research 3D artists on Fiverr** - look at portfolios, get quotes
3. **Start wireframing** the main screens
4. **Begin herb database** - research and document 10-20 herbs to start
5. **Set up project** - React + TypeScript + Tailwind boilerplate

---

## Notes

*Add your thoughts, decisions, and ideas here:*


