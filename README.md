# Friday-Fitness

AI personal trainer platform using wger + openclaw agent.

## Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Flutter App    │────▶│   wger API      │◀────│ openclaw Agent  │
│  (Mobile)       │     │   (Backend)     │     │ (AI Trainer)    │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## Repositories

| Repo | Purpose |
|------|---------|
| [Friday-Fitness](https://github.com/webwebb56/Friday-Fitness) | Main docs, orchestration |
| [Friday-Fitness-Backend](https://github.com/webwebb56/Friday-Fitness-Backend) | Django API (fork of wger) |
| [Friday-Fitness-Mobile](https://github.com/webwebb56/Friday-Fitness-Mobile) | Flutter app (fork of wger flutter) |

---

## Features

### Existing wger Features (No Changes Needed)

| Feature | Backend | Flutter App |
|---------|---------|-------------|
| **Workout plans** | Routine, Day, Slot models | Full UI for creating/editing |
| **Exercise logging** | WorkoutLog (reps, weight, RiR) | Gym mode with logging forms |
| **Rest timer** | `rest` field on WorkoutLog | Countdown timer with haptic feedback |
| **Session duration** | `time_start`, `time_end` on WorkoutSession | Displays duration in session view |
| **Progress tracking** | Historical logs, body measurements | Charts and history views |
| **REST API** | Full API at `/api/v2/` | - |

### New Feature: Set Duration Tracking

Track how long each set takes (from first rep to last rep) to analyze workout intensity and pacing.

**UI Flow:**
```
[Start Set] → Timer running (0:00, 0:01, 0:02...) → [Complete Set]
                                                         ↓
                                              Duration logged (e.g., 45s)
```

---

## Quick Start

### Backend

```bash
git clone https://github.com/webwebb56/Friday-Fitness-Backend.git
cd Friday-Fitness-Backend
python manage.py makemigrations
python manage.py migrate
docker-compose up
```

### Flutter App

```bash
git clone https://github.com/webwebb56/Friday-Fitness-Mobile.git
cd Friday-Fitness-Mobile
flutter run
```

### Agent Connection

Configure openclaw agent with:
- wger API base URL (e.g., `http://localhost:8000/api/v2/`)
- Authentication token from wger

---

## Agent Integration

### API Endpoints

| Endpoint | Purpose |
|----------|---------|
| `GET /api/v2/routine/` | List user's workout plans |
| `POST /api/v2/routine/` | Create new workout plan |
| `GET /api/v2/workoutlog/` | Query exercise history |
| `POST /api/v2/workoutlog/` | Log workout data |
| `GET /api/v2/workoutsession/` | Get session data (duration, notes) |
| `GET /api/v2/exercise/` | Search exercise database |
| `GET /api/v2/measurement/` | Body measurements over time |

### Example Agent Queries

```bash
# Get all logs for bench press in last 30 days
GET /api/v2/workoutlog/?exercise=5&date__gte=2024-01-01

# Get sessions with duration data
GET /api/v2/workoutsession/?date__gte=2024-01-01

# Find logs with rest time > 90 seconds
GET /api/v2/workoutlog/?rest__gte=90

# Get logs with set duration (new feature)
GET /api/v2/workoutlog/?set_duration__isnull=false
```

### Agent Capabilities

| Capability | How |
|------------|-----|
| Create workout plans | POST to `/api/v2/routine/` with days/exercises |
| Monitor progress | Query logs over time, calculate trends |
| Suggest progressions | Analyze weight/rep history, recommend increases |
| Track rest compliance | Compare actual rest vs. target rest |
| Analyze session duration | Query sessions, identify patterns |
| Coach feedback | Use set duration + rest data for intensity analysis |

---

## Technical Specification

### Backend Changes (Friday-Fitness-Backend)

**File**: `wger/manager/models/log.py`

Add to WorkoutLog model:
```python
set_duration = models.PositiveIntegerField(
    null=True,
    blank=True,
    verbose_name=_('Set duration (seconds)'),
    help_text=_('How long the set took from first to last rep')
)
```

**File**: `wger/manager/api/serializers.py`

Add `set_duration` to WorkoutLogSerializer fields.

**File**: `wger/manager/api/filtersets.py`

Add filters:
```python
'set_duration': ['exact', 'gt', 'gte', 'lt', 'lte'],
```

**Migration**: Create migration for new field.

### Flutter Changes (Friday-Fitness-Mobile)

**File**: `lib/models/workouts/log.dart`

Add field:
```dart
final int? setDuration;  // seconds
```

**File**: `lib/widgets/routines/gym_mode/log_page.dart`

Add set timer functionality:
1. "Start Set" button begins timer
2. Timer displays elapsed time during set
3. "Complete Set" stops timer and logs duration
4. Duration saved with other set data

### Files Summary

| Repo | File | Change |
|------|------|--------|
| Backend | `wger/manager/models/log.py` | Add `set_duration` field |
| Backend | `wger/manager/api/serializers.py` | Add field to serializer |
| Backend | `wger/manager/api/filtersets.py` | Add filter for querying |
| Backend | `wger/manager/migrations/` | New migration file |
| Mobile | `lib/models/workouts/log.dart` | Add `setDuration` field |
| Mobile | `lib/widgets/routines/gym_mode/log_page.dart` | Add set timer UI |

---

## Testing

1. **Backend**: Create log with set_duration via API, verify saved
2. **Flutter**: Start set timer, complete set, verify duration logged
3. **Agent**: Query logs with set_duration filter, verify data accessible

---

## Future Enhancements (Out of Scope)

- Tempo tracking (eccentric/concentric timing)
- Time under tension calculations
- Real-time tempo metronome
- Video form analysis
- Heart rate integration

---

## Contributing

1. Fork the relevant repo (Backend or Mobile)
2. Create a feature branch
3. Make changes following existing code style
4. Submit a pull request

---

## License

This project adapts [wger](https://github.com/wger-project/wger), licensed under AGPL-3.0.
