# Training calendar

A month calendar for a workout split that can bend. Skip a session or take a vacation, and the plan shifts so you still get the same workouts and the same rest days. It runs in the browser. Nothing is sent to a server.

Open it here: [wc.ironsanctum.com](https://wc.ironsanctum.com/)

You can also download `index.html` and double-click it. Safari and Chrome both work.

The plan stays in the browser you are using. Your phone and your laptop each keep their own copy until you save a file and load it on the other one.

## The starting split

A new calendar starts today. The week before today is visible and empty.

The usual cycle is seven days:

1. Gym Day 1
2. Gym Day 2
3. Cardio
4. Gym Day 3
5. Gym Day 4
6. Rest
7. Rest

Then it repeats. The cycle follows the days in order. It is not tied to Monday or any other weekday. The grid itself starts on Monday, so the month looks like a normal calendar.

## Skip a workout

Click a training day and choose **Skip this day**.

That day becomes Rest, and the skipped workout moves onto the next Rest day. The sessions in between stay in order.

Example: the next days are Cardio, Gym Day 3, Gym Day 4, Rest, Rest. You skip Cardio.

- That day becomes Rest
- The first Rest becomes Cardio
- Gym Day 3 and Gym Day 4 stay where they are

You still have five training days and two rest days. Skipping a day that is already Rest does nothing, because there is no workout to move.

## Vacation

Click a day and choose **Mark as vacation**. You can mark one day or several.

Vacation pauses the plan. The next day you are back, you continue with the session you would have done. A vacation on the day after Gym Day 1 means the following day is still Gym Day 2.

## Change several days at once

In **Shift days** on the right:

- **From today, for** a number of days, then **Skip** or **Vacation**.
- **Select a range**, click the first day and the last day on the calendar, then skip them, mark them as vacation, or clear those marks.

## Build your own split

The list under **Sequence** is your program: which days you train, which days you rest, and what each one is called.

Rename a day, switch it between **Train** and **Rest**, move it up or down, add a day, or remove one. Those edits stay in the list until you apply them.

Choose a date next to **Apply new sequence from**, then press **Apply**.

- That date becomes day 1 of the new split.
- Days before that date are cleared.
- Skips and vacations on that date or later stay.

If today is the 24th and you apply a new split from the 25th, the 24th becomes empty and the 25th is the first day of the new program.

## One day that is different

Click any date. At the bottom of the little window:

- **Custom workout, this day only.** Give that day its own name, such as Hill run. The days around it stay on the normal split. A rest day can show Hill run, with a small note that the split underneath is still Rest.
- **Note for this day.** A private note for that date. It does not change any other day.

Clear either one from the same window. An empty day can hold a note or a custom workout too.

## Exercises

On the right, between **Shift days** and **Key**, there is a list you fill in yourself. Use it for exercises you want to track through the week. It is not tied to any date on the calendar.

Type a name and press **Add**, or press Enter. Each name gets a checkbox. Tick it when you have done that exercise, and untick it whenever you like. The × next to a name removes that exercise.

**Clear ticks** removes the ticks and keeps the names, so you can use the same list again. **Clear the list** asks first, then removes every exercise.

The list is saved with your settings and comes back when you load them. **Reset saved plan** leaves the list in place.

## Move through the months

- **Today** brings you back to the current week.
- **Previous** and **Next** slide the months. They keep going. There is no last month.
- **Add month** shows more months at once, up to three years. **Fewer** takes one away. The calendar starts with three months.

## Keep a copy

**Save settings** downloads a file called `training-calendar-settings.json`. Keep it somewhere you will find it. It holds your split, your start date, skips, vacations, notes, one-off workouts, and the exercise list, including days that are already in the past.

**Load settings** reads that file and puts the saved plan back. This is how you move the plan to another computer or browser, or undo a stretch of changes you did not want to keep.

**Reset saved plan** starts a fresh default split from today. The week before today stays on the calendar, empty. The exercise list stays. Reset does not delete the file you downloaded.

## A few things worth knowing

Each browser keeps its own plan. Opening the page on a friend's computer shows their calendar, not yours.

Reload the page and your plan is still there. Load a saved file when you want the older copy back.

Click a day again to change or remove a skip, a vacation, a note, or a custom workout.
