## Hooks 
- useGrade as example, write about each request + axios with jwt
- useSwipeGesture write about that

## SetWeekAndYear 
```ts
const setWeekAndYear = useCallback((weekNumber: number, year: number) => {
    /* Relevant information:
     * In Denmark, week numbers are specialized by the ISO-8601 standard. https://en.wikipedia.org/wiki/ISO_week_date
     * This means that the first week of the year is the week including Jan. 04.
     * Which in turn means that Monday of week one might be in December of last year.
     */
    const jan4th = new Date(Date.UTC(year, JANUARY, 4));

    // Adjust dayOfWeek to follow ISO (Monday = 1, Sunday = 7)
    let dayOfWeek = jan4th.getUTCDay();
    dayOfWeek = dayOfWeek === 0 ? 7 : dayOfWeek; // Make Sunday (0) become 7

    // Subtract (dayOfWeek - 1) days to move back to the Monday of that week
    const mondayWeekOne = new Date(jan4th.getTime() - (dayOfWeek - 1) * DAY_IN_MILLISECONDS);

    // Calculate the selected date based on the week number
    const selectedDate = new Date(mondayWeekOne.getTime() + (weekNumber - 1) * 7 * DAY_IN_MILLISECONDS);
    setCurrentDate(selectedDate);

    // Get the current day of the week (1 = Monday, 7 = Sunday)
    const today = new Date();
    const currentDayOfWeek = today.getUTCDay() || 7;

    // Calculate the offset in days between the current day of the week and Monday
    const daysOffset = currentDayOfWeek - 1;

    // Adjust the selected date by the offset
    const adjustedDate = new Date(selectedDate);
    adjustedDate.setUTCDate(selectedDate.getUTCDate() + daysOffset);

    setCurrentDate(adjustedDate);
  }, []);
```