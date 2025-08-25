# Pitcher Roles Analysis Using the Usage of Offspeed Pitches (Reds Hackathon 2024)

## Overview

This project was a part of a team submission towards the Cincinnati Reds Hackathon that was held in 2024. The prompt at the time was to identify characteristics of pitchers that lead to success in their particular role, and to figure out which players may have success in a different role.

For the purpose of simplifying the pitching roles, our team has decided to classify pitchers into 2 groups: starters and relievers. This particular Jupyter notebook analyzes the offspeed pitch usage differences between starters and relievers, particularly focused on the quality of the offspeed pitch. 


## Data Analysis Method

Season-level pitcher data from FanGraphs, provided as a CSV from the competition organizer, was used for the analysis. Four-seam fastballs and cutters were classified as "fastballs", and the rest of the types of pitches were classified as "offspeed pitches". A threshold of 0.025 was used to determine if the pitch type of a pitcher was of high quality.

Basic EDA was conducted by analyzing the ratio of starters and relievers having good quality offspeed pitches. Particularly, this data analysis involves how many different types of off-speed pitches a pitcher had with good quality.

## Results

A significant disparity between starters and relievers showed up when looking at the number of offspeed pitches they had, along with whether they were an effective pitch or not. 

When it comes to **having** offspeed pitches, both roles had a high ratio of having a "1st offspeed" pitch, but starters had a significantly higher ratio of having 2nd and 3rd offspeed pitches. Nearly all starters (97.3%) had at least 2 offspeed pitches, and more than half of starters (53.8%) had 3 or more offspeed pitches. But, only 68.8% of relievers had 2 offspeed pitches, and only 12.5% of relievers had 3 or more offspeed pitches.

When it comes to **having good quality** offspeed pitches, disparities became worse. Analysis was conducted again after filtering pitchers with WPA and WAR to ensure that only players who have performed above a certain threshold were included. Again, most starters had effective 1st and 2nd offspeed pitches (98.5%). Above half (56.9%) had effective 3rd offspeed pitches. But when it comes to relievers, only 61% had effective 2nd offpseed pitches, and only 3.95% had effective 3rd offspeed pitches.

Therefore, I determined which relievers may perform well as a starter based on the offspeed pitches they had. 4 candidates appeared based on this method of approach, with the players being Ryan Pressly, Jimmy Herget, Jhoan Duran, and Hunter Harvey. Particularly, **Jimmy Herget** and **Hunter Harvey** seem more fitting based on the pitch quality values.

