/// 
(() => {

    const PROJECT_NAME = "Peregrine";

    const today = new Date();

    const month = today.toLocaleString("en-US", {
        month: "long"
    });

    const date = today.getDate();
    const year = today.getFullYear();

    const pause = ms => new Promise(resolve =>
    setTimeout(resolve, ms)
    );

    async function announce(text, delay = 500) {
    await speak(String(text));
    await pause(delay);
    }

    const START = 8 * 60; // 8AM
    const END = 23 * 60; // 11PM
    const INTERVAL = 30 * 60 * 1000; // Every 30 minutes

    // Stop previous instance if running
    if (window.outlookMeetingTimer) {
        clearInterval(window.outlookMeetingTimer);
        speechSynthesis.cancel();
    }

    let running = false;

    async function checkMeetings() {
        // Prevent overlapping executions
        if (running) return;
        running = true;

        try {
            const parseTime = (hour, minute, period) => {
                let h = Number(hour);
                const m = Number(minute || 0);

                if (period?.toUpperCase() === "PM" && h !== 12) h += 12;
                if (period?.toUpperCase() === "AM" && h === 12) h = 0;

                return h * 60 + m;
            };

            const timeRegex =
                /\b(1[0-2]|0?[1-9]):?([0-5]\d)?\s*(AM|PM)\b/gi;

            const elements = [
                ...document.querySelectorAll(
                    '[data-testid*="event"], ' +
                    '[data-automation-type*="event"], ' +
                    '[class*="calendarEvent"], ' +
                    '[role="button"][aria-label]'
                )
            ];

            const meetings = [];

            elements.forEach(el => {
                const text = [
                    el.getAttribute("aria-label"),
                    el.getAttribute("title"),
                    el.innerText
                ].filter(Boolean).join(" ");

                if (!text.trim()) return;

                if (/all.day|reminder|task|cancelled|canceled/i.test(text)) {
                    return;
                }

                const matches = [...text.matchAll(timeRegex)];
                if (matches.length < 2) return;

                const start = parseTime(
                    matches[0][1],
                    matches[0][2],
                    matches[0][3]
                );

                const end = parseTime(
                    matches[1][1],
                    matches[1][2],
                    matches[1][3]
                );

                if (start < START || end > END || end <= start) return;

                meetings.push({
                    title: el.innerText?.trim().split("\n")[0] || "Meeting",
                    start: matches[0][0],
                    end: matches[1][0],
                    startMinutes: start,
                    endMinutes: end
                });
            });

            const unique = [
                ...new Map(
                    meetings.map(m => [
                        `${m.title}-${m.start}-${m.end}`,
                        m
                    ])
                ).values()
            ];

            unique.sort(
                (a, b) => a.startMinutes - b.startMinutes
            );

            console.table(unique);

            // Check current time
            const now = new Date();
            const currentMinutes =
                now.getHours() * 60 + now.getMinutes();

            // Only announce between 8 AM and 11 PM
            if (currentMinutes < START || currentMinutes >= END) {
                console.log("Outside announcement hours.");
                return;
            }

            // Do not speak during a scheduled meeting
            const activeMeeting = unique.find(
                m =>
                currentMinutes >= m.startMinutes &&
                currentMinutes < m.endMinutes
            );

            if (activeMeeting) {
                console.log(
                    `Currently in meeting: ${activeMeeting.title}. Speech skipped.`
                );
                return;
            }

            if (unique.length === 0) {
                console.log("No meetings scheduled today.");
                return;
            }

            speechSynthesis.cancel();

            function speak(text) {
                return new Promise(resolve => {
                    const utterance =
                        new SpeechSynthesisUtterance(text);

                    utterance.lang = "en-US";
                    utterance.rate = 0.9;
                    utterance.pitch = 1;
                    utterance.volume = 1;

                    utterance.onend = resolve;
                    utterance.onerror = resolve;

                    speechSynthesis.speak(utterance);
                });
            }

            await speak(
                `You have ${unique.length} scheduled meetings today.`
            );

            
            /// CALENDAR.....TITLE.....DATE.....<month>...<date>...<year>.....PROJECT...<project_name>.....BEGIN.....TITLE...<meeting_title>.....STARTS AT...<meeting_start>.....ENDS AT...<meeting_end>.....TITLE...<meeting_title>.....STARTS AT...<meeting_start>.....ENDS AT...<meeting_end>.....STOP" 

            /*
            for (const meeting of unique) {
                await speak(
                    `${meeting.title}. ` +
                    `Starts at ${meeting.start}. ` +
                    `Ends at ${meeting.end}.`
                );
            }
            */

            // Calendar header
            await announce("CALENDAR", 1000);
            await announce("TITLE", 1000);
            await announce("DATE");
            await announce(month);
            await announce(date);
            await announce(year, 1000);

            await announce("PROJECT");
            await announce(PROJECT_NAME, 1000);

            await announce("BEGIN", 1000);

            // Meetings
            for (const meeting of unique) {
                await announce("TITLE");
                await announce(meeting.title, 1000);

                await announce("STARTS AT");
                await announce(meeting.start, 1000);

                await announce("ENDS AT");
                await announce(meeting.end, 1000);
            }

            // Calendar footer
            await announce("STOP");

        } catch (error) {
            console.error("Meeting announcer error:", error);
        } finally {
            running = false;
        }
    }

    // Run immediately
    checkMeetings();

    // Run every 15 minutes
    window.outlookMeetingTimer = setInterval(
        checkMeetings,
        INTERVAL
    );

    console.log(
        "Outlook meeting announcer started. Running every 15 minutes."
    );
})();

