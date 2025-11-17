---
title: "Habitizer — Android Habit Tracking App"
description: "An Android app built in Java + Android Studio to help users build consistent habits using reminders and streaks."
pubDate: 2024-05-01
heroImage: '/src/assets/blog-placeholder-4.jpg'

tags: ["Java", "Android Studio", "Mobile App", "Software Engineering"]
---


## Overview
Habitizer is a habit-tracking Android application built using **Java, Android Studio, and RecyclerView components**.  
It helps users create habits, monitor progress, and maintain streaks through daily check-ins.

This was one of my first complete Android projects where I learned how UI elements, adapters, and persistent storage come together.

---

## Features
- Add, edit, and delete habits  
- Track progress through streaks  
- Dynamic home screen with RecyclerView  
- Custom sorting and filtering  
- Local data persistence  
- Clean, minimal interface

---

## Technical Concepts Learned
- RecyclerView + adapters  
- Activities & Fragments  
- UI/UX layout design  
- Intent-based navigation  
- Data model structuring  
- Java OOP practices  
- Debugging with Logcat  

---

## Challenges
The most difficult part was synchronizing the RecyclerView with the underlying habit list after edits or deletions.  
I learned to use `notifyItemChanged()`, `notifyItemRemoved()`, and `notifyDataSetChanged()` in the right places.

---

## Repository or Demo
(You can add a link later if needed.)

