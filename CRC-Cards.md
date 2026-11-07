| Class: Patient | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain the patient's personal information (name, age). | • BodyMetrics |
| 2. Hold the patient's current BodyMetrics. | • TreatmentPlan |
| 3. Hold the active TreatmentPlan and previous plans. | • AvailabilityPreferences |
| 4. Hold the patient's AvailabilityPreferences. |  |

| Class: BodyMetrics | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain body parameters (height, weight, affected joints). | • Patient |
| 2. Record when and where the metrics were updated (account creation or doctor visit). |  |
| 3. Have methods to update contained information. |  |

| Class: TreatmentPlan | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain the physician's prescribed exercises and medications. | • PrescribedExercise |
| 2. Record the prescribing physician, date and version. | • Medication |
| 3. Return the exercises prescribed for a given day. | • Patient |
| 4. Act as the upper limit for any exercise adjustment. |  |

| Class: PrescribedExercise | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain exercise information (name, sets, reps or duration, instructions). | • TreatmentPlan |
| 2. Contain which days the exercise is scheduled. | • ExerciseOption |

| Class: Medication | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain medication information (name, dose, instructions such as "with food"). | • TreatmentPlan |
| 2. Know if it is taken on a schedule or only as needed (when pain is high). | • MedicationLog |
| 3. Contain the scheduled times for scheduled medications. | • ReminderScheduler |

| Class: DailyCheckIn | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain one day's answers (pain level and duration, sleep, mood, nutrition, medication taken). | • WeatherSnapshot |
| 2. Attach the day's weather automatically. | • MedicationLog |
| 3. Validate that the check-in is complete before saving. | • CheckInRepository |

| Class: WeatherSnapshot | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain weather information at a given time (temperature, conditions, humidity, air pressure). | • WeatherService |
| 2. Be stored with each check-in so weather can be compared to pain. | • DailyCheckIn |

| Class: ExerciseSession | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain the exercise option chosen and its scheduled time. | • ExerciseOption |
| 2. Record the status (done, skipped, not done). | • ExerciseAdjuster |
| 3. Record pain during and after the exercise (none, some, a lot). | • ActivityLogRepository |

| Class: MedicationLog | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Record each dose's scheduled time, actual time and status (taken, skipped, snoozed). | • Medication |
| 2. Record the pain level when an as-needed medication is taken. | • ReminderScheduler |
|  | • ActivityLogRepository |

| Class: DailyPlan | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain everything shown on the main page for one day (weather, advice message, exercise and time, medications due). | • DailyPlanner |
| 2. Know if the daily check-in is done. | • ExerciseOption |
|  | • PainForecast |

| Class: DailyPlanner | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Build the DailyPlan each day. | • CareAdvisor |
| 2. Get weather and recent history. | • ExerciseAdjuster |
| 3. Request exercise options and pain forecast from the CareAdvisor. | • ExerciseScheduler |
| 4. Request exercise times from the ExerciseScheduler. | • WeatherService |

| Class: ExerciseOption | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain one choice the patient can pick (Gentle, Full plan, Rest). | • PrescribedExercise |
| 2. Contain the exercises with adjusted sets and total duration. | • DailyPlan |
| 3. Know if it is the suggested option and why. |  |

| Class: ExerciseAdjuster | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Determine the allowed exercise intensity from recent pain during and after exercises. | • TreatmentPlan |
| 2. Step intensity down when pain is too high and back up when pain improves. | • ExerciseSession |
| 3. Never allow intensity above the TreatmentPlan. | • DailyCheckIn |
| 4. Apply safety rules (very high pain → rest and suggest contacting the doctor). |  |

| Class: CareAdvisor (interface) | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** AiCareAdvisor, RuleBasedCareAdvisor |
| **Responsibilities** | **Collaborators** |
| 1. Define a method to suggest exercise options with a recommended one and a message. | • DailyPlanner |
| 2. Define a method to predict pain and give an action plan. | • ExerciseOption |
|  | • PainForecast |

| Class: AiCareAdvisor | |
| :--- | :--- |
| **Superclass:** CareAdvisor | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Build a prompt from recent history, weather and the treatment plan. | • LlmClient |
| 2. Read the AI response into exercise options and a pain forecast. | • ExerciseAdjuster |
| 3. Keep suggestions within the limits set by the ExerciseAdjuster. |  |

| Class: RuleBasedCareAdvisor | |
| :--- | :--- |
| **Superclass:** CareAdvisor | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Suggest exercise options and predict pain using simple rules (pain trend, weather). | • ExerciseAdjuster |
| 2. Act as a fallback when the AI is unavailable. |  |

| Class: PainForecast | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain the predicted pain range and confidence. | • CareAdvisor |
| 2. Contain the main factors behind the prediction. | • DailyPlan |
| 3. Contain the suggested action plan. |  |

| Class: LlmClient | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Send prompts to the AI service and return the response. | • AiCareAdvisor |
| 2. Handle timeouts and errors. |  |

| Class: ExerciseScheduler | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Suggest multiple exercise times that are free and outside times to avoid. | • AvailabilityPreferences |
| 2. Prefer times when the patient usually feels best. | • CalendarSource |
| 3. Save the time chosen by the patient. | • ExerciseSession |

| Class: AvailabilityPreferences | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain the list of times to avoid (time range and repeat, e.g. every day or Sundays). | • Patient |
| 2. Allow addition and removal of times to avoid. | • ExerciseScheduler |

| Class: CalendarSource (interface) | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** GoogleCalendarSource, DeviceCalendarSource, OutlookCalendarSource |
| **Responsibilities** | **Collaborators** |
| 1. Define a method to return busy times for a given day. | • ExerciseScheduler |
| 2. Only read events, never change or delete them. |  |

| Class: GoogleCalendarSource | |
| :--- | :--- |
| **Superclass:** CalendarSource | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Return busy times from the patient's Google Calendar. | • ExerciseScheduler |

| Class: DeviceCalendarSource | |
| :--- | :--- |
| **Superclass:** CalendarSource | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Return busy times from the phone's calendar. | • ExerciseScheduler |

| Class: OutlookCalendarSource | |
| :--- | :--- |
| **Superclass:** CalendarSource | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Return busy times from the patient's Outlook calendar. | • ExerciseScheduler |

| Class: ReminderScheduler | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Schedule medication and exercise notifications. | • Medication |
| 2. Handle "remind me in 15 minutes", skip and change time. | • MedicationLog |
| 3. Update the logs with the patient's response. | • ExerciseSession |

| Class: TrendAnalyzer | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Calculate the pain trend over a period (better, worse, stable). | • CheckInRepository |
| 2. Compare pain with sleep, exercise, weather and medication taken. | • ActivityLogRepository |
| 3. Produce Insights from these comparisons. | • Insight |

| Class: Insight | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain one finding (factor, direction, strength). | • TrendAnalyzer |
| 2. Contain a plain-language description of the finding. | • DoctorReportGenerator |

| Class: DoctorReportGenerator | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Generate a PDF report for the physician. | • TrendAnalyzer |
| 2. Include patient info, treatment plan, pain chart and insights. | • PatientRepository |
| 3. Include exercise and medication adherence, exercise changes and as-needed medication use. | • CheckInRepository |
|  | • ActivityLogRepository |

| Class: PatientRepository | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Store and return the Patient, BodyMetrics and TreatmentPlans. | • Patient |
| 2. Allow updating the patient's information and adding new plans. | • TreatmentPlan |

| Class: CheckInRepository | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Store and return DailyCheckIns. | • DailyCheckIn |
| 2. Have methods to return check-ins for a date range. |  |

| Class: ActivityLogRepository | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Store and return ExerciseSessions and MedicationLogs. | • ExerciseSession |
| 2. Have methods to return logs for a date range. | • MedicationLog |

| Class: WeatherService | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Return current weather and forecast for the patient's location. | • WeatherSnapshot |

| Class: DemoDataSeeder | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Generate sample history (check-ins, sessions, medication logs) for the demo. | • CheckInRepository |
|  | • ActivityLogRepository |
