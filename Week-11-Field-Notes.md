For this week's assignment, I chose to compare weekday and weekend ridership on the New York City subway. At first, I considered comparing Seoul and New York, but the datasets I found used different counting methods and handled transfer stations differently. This made a direct comparison difficult, so I focused on New York. I wanted to see how much its busiest weekday stations change on weekends.

I used MTA's hourly subway ridership data from data.ny.gov. I chose the 20 station complexes with the highest average daily weekday entries in October 2025. I calculated the daily averages using 23 weekdays and 8 weekend days, except for Flushing-Main St's weekend average, which uses six days, and saved them as a CSV file. On the page, I used fetch() to read the CSV, Number() to convert the values from text to numbers, and map() to calculate the weekend percentage change. I also used sort() so the list can be sorted in two ways 'Most weekday entries' and 'Biggest weekend drop %'. To make the values easy to compare, I placed the weekday and weekend bars together and showed the numbers beside them.

When I changed the sort order, different stations stood out. By weekday entries, Times Square is at the top, but by weekend percentage drop, Lexington Av/51-53 Sts comes first. Entries at this station drop by about 65% on weekends, while Canal St drops by about 8%. Stations such as Chambers St/WTC (60%) and Rockefeller Ctr (59%) also moved toward the top when sorted by weekend drop. I could see more clearly how busy each station is on weekdays and how much its ridership changes on weekends.

(The daily data showed almost no entries at Flushing-Main St on October 25–26. The 7 train did not serve the station that weekend because of track work, so I excluded those dates and used the remaining six weekend days to calculate its average.)

[Website](https://choisy0507.github.io/front-end-web/week-11/)

