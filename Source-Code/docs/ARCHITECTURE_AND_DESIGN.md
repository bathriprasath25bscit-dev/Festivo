# Festivo — Tamil Festivals & Cultural Guide App
## Architecture, Design System & Development Specification

---

## 1. Requirements Analysis

### 1.1 Vision & Purpose
**Festivo** is an offline-first mobile application designed to preserve, educate, and assist users in celebrating **Tamil festivals**. It bridges cultural heritage with modern convenience by providing authentic information on traditions, cultural significance, Tamil & Gregorian celebration dates, and actionable preparation checklists.

### 1.2 Target Audience
- **Tamil Diaspora & Families**: Seeking authentic rituals, dates, and step-by-step guides to celebrate festivals away from home.
- **Younger Generations**: Looking for accessible, engaging explanations of *why* traditions are practiced.
- **Cultural Enthusiasts & Travelers**: Interested in Tamil heritage, temple festivals, and local celebrations.

### 1.3 Functional Requirements
1. **Festival Discovery & Exploration**: Browse major and regional Tamil festivals (e.g., *Pongal, Puthandu, Deepavali, Thaipusam, Karthigai Deepam, Aadi Perukku, Navaratri, Maha Shivaratri*).
2. **Dual Calendar System**: View celebration dates mapped to both the **Gregorian Calendar** and the **Tamil Panchangam** (Tamil month, *Nakshatra*, *Thithi*).
3. **Rich Cultural Content**: Detailed breakdowns of history, cultural significance, rituals, traditional attire, and festive foods.
4. **Interactive Activity & Checklist Planner**: Pre-built preparation checklists per festival (e.g., shopping, *kolam* prep, *puja* items) with ability to add custom tasks, check off items, and track completion progress.
5. **Search & Categorization**: Filter festivals by Tamil month, category (Harvest, Temple, Seasonal, Spiritual), or keyword.
6. **Bookmarks & Reminders**: Save favorite festivals and schedule local push notifications ahead of celebration dates.
7. **Offline-First Access**: Core festival data, guides, and user checklists must work seamlessly without an internet connection.

### 1.4 Non-Functional Requirements
- **Performance**: App launch < 2s; smooth 60fps scrolling and transitions.
- **Accessibility**: WCAG AA contrast ratios, scalable fonts, screen-reader labels.
- **Localization Ready**: Architecture supporting English (`en`) and Tamil (`ta`) content switching.
- **Data Persistence**: Reliable local storage for user checklists, bookmarks, and preferences.

---

## 2. Technology Stack

| Layer | Technology | Rationale |
| :--- | :--- | :--- |
| **Framework** | **React Native (Expo SDK)** | Cross-platform (iOS & Android) from a single codebase with fast iteration and native performance. |
| **Language** | **TypeScript (Strict Mode)** | Type safety for complex festival data models, navigation params, and state management. |
| **Navigation** | **Expo Router (File-based)** | Clean, type-safe stack and tab navigation with built-in deep linking. |
| **State Management** | **Zustand** | Lightweight, boilerplate-free global state for checklists, bookmarks, and settings. |
| **Local Storage** | **AsyncStorage / Expo SQLite** | Fast key-value persistence for user preferences and structured storage for checklists & offline data. |
| **Notifications** | **Expo Notifications** | Local scheduled reminders for upcoming festivals without requiring a backend server. |
| **UI & Icons** | **React Native Paper / Custom Design System + Lucide Icons** | Consistent theming, accessible components, and crisp vector iconography. |
| **Localization** | **i18next / expo-localization** | Seamless switching between English and Tamil (`ta`). |
| **Testing** | **Jest + React Native Testing Library** | Unit testing for state/utils and component integration tests. |

---

## 3. Design System

### 3.1 Color Palette (Inspired by Tamil Heritage)
- **Primary**:
  - `Kumkum Vermilion` (`#C62828`) — Primary actions, active states, cultural highlights.
  - `Temple Gold` (`#D4AF37`) — Accents, badges, auspicious date markers.
- **Secondary**:
  - `Peacock Teal` (`#00695C`) — Secondary actions, category tags, calm contrast.
  - `Turmeric Yellow` (`#F9A825`) — Warnings, highlights, festive banners.
- **Neutrals (Light Mode)**:
  - `Ivory Canvas` (`#FAF7F2`) — Primary background (warm, paper-like).
  - `Sandstone` (`#F0EAE1`) — Card surfaces, secondary containers.
  - `Charcoal Ink` (`#1E1E1E`) — Primary text.
  - `Muted Slate` (`#616161`) — Secondary text, captions.
- **Neutrals (Dark Mode)**:
  - `Obsidian` (`#121212`) — Primary background.
  - `Deep Bronze` (`#1E1B18`) — Card surfaces.
  - `Warm White` (`#F5F0E6`) — Primary text.

### 3.2 Typography
- **Display / Headings**: `Noto Serif` / `Playfair Display` (evokes editorial & cultural warmth).
- **Body / UI**: `Inter` / `System Sans` (high legibility on mobile screens).
- **Tamil Script**: `Noto Sans Tamil` (clean rendering for Tamil festival names and terms).
- **Scale**: `H1 (28px Bold)`, `H2 (22px SemiBold)`, `H3 (18px SemiBold)`, `Body (15px Regular)`, `Caption (12px Medium)`.

### 3.3 Spacing & Elevation
- **8pt Grid System**: `4px, 8px, 16px, 24px, 32px, 48px`.
- **Border Radius**: Cards (`16px`), Buttons (`12px`), Chips/Badges (`20px`).
- **Elevation**: Subtle warm shadows (`shadowColor: '#3E2723'`, `shadowOpacity: 0.08`, `shadowRadius: 8`).

---

## 4. Screens & User Flows

### 4.1 Screen Inventory
1. **Onboarding / Welcome Screen** *(First launch only)*
   - Brief 3-slide introduction to Festivo's features (Explore, Calendar, Checklist Planner) + Language selection (`English` / `தமிழ்`).
2. **Home (Discover) Screen**
   - **Hero Banner**: Countdown to the next upcoming Tamil festival (e.g., *"Thai Pongal in 14 Days"*).
   - **Quick Categories**: Horizontal chips (*Harvest, Temple, Spiritual, Seasonal*).
   - **Featured Festivals**: Curated cards with imagery, Tamil month, and brief tagline.
   - **Active Checklists**: Quick-resume widget for ongoing festival preparations.
3. **Calendar Screen**
   - **Monthly / Yearly Toggle**: Interactive calendar grid highlighting festival dates.
   - **Tamil Month Header**: Displays corresponding Tamil month (e.g., *Thai, Maasi, Panguni*).
   - **Agenda List**: Chronological list of festivals for the selected month with auspicious indicators.
4. **Festival Detail Screen**
   - **Header**: Full-bleed hero image, festival name (English & Tamil), date badge, bookmark & share buttons.
   - **Tabbed Content**:
     - *Overview*: History & cultural significance.
     - *Traditions & Rituals*: Step-by-step customs and *puja* practices.
     - *Foods & Recipes*: Traditional dishes associated with the festival.
     - *Plan*: Direct CTA to open/create the festival's preparation checklist.
5. **Planner & Checklists Screen**
   - **Festival Selector**: Filter tasks by festival or view all active plans.
   - **Progress Bar**: Visual completion percentage (e.g., `6 / 10 tasks completed`).
   - **Task List**: Categorized items (*Shopping, Home Prep, Puja, Cooking*) with checkboxes, due-date tags, and ability to add/delete custom tasks.
6. **Cultural Guides Screen**
   - **Editorial Articles**: Deep-dive guides on *Kolam* art, *Panchangam* basics, *Temple Etiquette*, and *Traditional Attire*.
7. **Search & Filter Screen**
   - Instant search by festival name, Tamil month, deity, or tradition, with recent searches and category filters.
8. **Settings & Saved Screen**
   - Bookmarked festivals, notification lead-time preferences (1 day, 3 days, 1 week before), language toggle, and dark/light theme switch.

### 4.2 Navigation Flow
```mermaid
flowchart TD
    A[App Launch] -->|First Time| B[Onboarding]
    A -->|Returning| C[Main Tab Navigator]
    B --> C

    subgraph MainTabs [Bottom Tab Navigator]
        T1[Home / Discover]
        T2[Calendar]
        T3[Planner / Checklists]
        T4[Guides]
        T5[Saved & Settings]
    end

    C --> T1
    C --> T2
    C --> T3
    C --> T4
    C --> T5

    T1 -->|Tap Festival| D[Festival Detail]
    T1 -->|Tap Search| E[Search & Filter Modal]
    T2 -->|Tap Date/Event| D
    E -->|Select Result| D
    D -->|Tap 'Start Planning'| T3
    T4 -->|Tap Article| F[Guide Reader Screen]
```

---

## 5. Data Models (TypeScript)

```typescript
export type FestivalCategory = 'harvest' | 'temple' | 'spiritual' | 'seasonal' | 'new_year';

export interface TamilDate {
  monthEn: string;       // e.g., "Thai"
  monthTa: string;       // e.g., "தை"
  day?: number;          // e.g., 1
  nakshatra?: string;    // e.g., "Poosam"
  thithi?: string;       // e.g., "Pournami"
}

export interface Tradition {
  id: string;
  title: string;
  description: string;
  timeOfDay?: 'morning' | 'afternoon' | 'evening' | 'all_day';
}

export interface Festival {
  id: string;
  slug: string;
  nameEn: string;
  nameTa: string;
  category: FestivalCategory;
  shortDescription: string;
  significance: string;
  history: string;
  gregorianDate: string; // ISO-8601 e.g., "2027-01-14"
  durationDays: number;
  tamilDate: TamilDate;
  heroImage: string;
  traditions: Tradition[];
  traditionalFoods: string[];
  defaultChecklist: Omit<ChecklistItem, 'id' | 'isCompleted' | 'isCustom'>[];
}

export interface ChecklistItem {
  id: string;
  festivalId: string;
  title: string;
  category: 'shopping' | 'puja' | 'home_prep' | 'cooking' | 'other';
  isCompleted: boolean;
  isCustom: boolean;
  notes?: string;
}

export interface CulturalGuide {
  id: string;
  title: string;
  subtitle: string;
  readTimeMinutes: number;
  coverImage: string;
  contentMarkdown: string;
  relatedFestivalIds: string[];
}

export interface UserPreferences {
  language: 'en' | 'ta';
  theme: 'light' | 'dark' | 'system';
  reminderDaysBefore: number; // e.g., 1, 3, 7
  notificationsEnabled: boolean;
  bookmarkedFestivalIds: string[];
}
```

---

## 6. Application Architecture

Festivo follows a **Feature-Based Modular Architecture** with clear separation of concerns:

```mermaid
flowchart TB
    subgraph Presentation [Presentation Layer]
        Screens[Screens & Expo Router]
        Components[Reusable UI & Design System]
    end

    subgraph Domain [State & Domain Layer]
        Stores[Zustand Stores: Festival, Planner, Preferences]
        Hooks[Custom Hooks: useUpcomingFestival, useChecklistProgress]
    end

    subgraph Data [Data & Infrastructure Layer]
        StaticData[Local JSON/TS Festival & Guide Datasets]
        Storage[AsyncStorage / SQLite Persistence]
        Notifs[Expo Notifications Service]
    end

    Presentation --> Domain
    Domain --> Data
```

### Directory Structure (Planned)
```text
Source-Code/
├── docs/
│   └── ARCHITECTURE_AND_DESIGN.md
├── app/                    # Expo Router file-based routes
│   ├── (tabs)/             # Bottom tab screens (home, calendar, planner, guides, settings)
│   ├── festival/[id].tsx   # Festival detail screen
│   ├── guide/[id].tsx      # Cultural guide reader
│   └── search.tsx          # Search modal
├── src/
│   ├── components/         # Design system & shared UI components
│   ├── data/               # Curated offline Tamil festival & guide datasets
│   ├── hooks/              # Custom React hooks
│   ├── models/             # TypeScript interfaces
│   ├── services/           # Notification & storage services
│   ├── store/              # Zustand state stores
│   └── theme/              # Colors, typography, spacing tokens
└── __tests__/              # Unit & component tests
```

---

## 7. Development Roadmap

| Phase | Milestone | Key Deliverables |
| :--- | :--- | :--- |
| **Phase 1** | **Foundation & Design System** | Expo + TypeScript setup, Expo Router configuration, Theme tokens (colors, typography), and core UI components. |
| **Phase 2** | **Core Data & Discovery** | Festival & Guide TypeScript models, curated offline dataset (10+ major Tamil festivals), Home & Search screens. |
| **Phase 3** | **Calendar & Detail Views** | Dual Tamil/Gregorian Calendar screen, Festival Detail screen with Traditions & Foods tabs. |
| **Phase 4** | **Planner & Notifications** | Interactive Checklist Planner (Zustand + AsyncStorage), custom task creation, and local push notification reminders. |
| **Phase 5** | **Localization, Polish & QA** | Tamil (`ta`) translation support, Dark Mode polish, unit/integration tests, and production build verification. |
