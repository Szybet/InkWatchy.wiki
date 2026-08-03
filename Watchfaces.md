# List of all watchfaces in InkWatchy

## Native ones
#### InkField
- Made by Szybet
- Inspired by starfield watchface
- Interactive, supports watchface modules (on the bottom)

![image](https://github.com/user-attachments/assets/f62ff959-a2b6-4caf-af19-9d909aefdb2a)

#### Taychron
- Contributed by [Taylock2](https://github.com/Taylock2)

![image](https://github.com/user-attachments/assets/e37c3c7d-7d5a-4aa9-9ffb-46e56bfe56be)

### Slate
- Contributed by [Subbok](https://github.com/Subbok)

![image](https://github.com/user-attachments/assets/9617a49b-3eed-4aa2-b5ca-916f84104b26)

### Domain
- Contributed by [DomainOfThePublic](https://github.com/DomainOfThePublic)
- Spin-off of the InkField watchface
- Interactive, supports watchface modules (on the bottom)

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/f906a66c-9f39-4e83-a345-8d97b7e03b08" />

### Terrain
- Designed by offseteyebrow, coded by Szybet
- Supports watchface modules
- First citizen for yatchy lp core: A whole custom font designed for it, then ported back to inkwatchy (which means the change is barely visible) 
<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/2dcffdb3-ff0d-4131-8684-9852d76670d5" />

### Orbital
- By [defaltastra](https://github.com/defaltastra) based on the original orbital watchface
- Explanation of the watchface:
  * Minute Ring: outermost, tracks 0-60 minutes clockwise
  * Hour Ring: second out, tracks 0-24 hours clockwise, hits 12:00 PM at the bottom (6 o'clock position)
  * Night-Time Indicator: thin arc marking the span between sunset and sunrise
  * Day Ring: third out, tracks current day of month
  * Month Ring: innermost, tracks current month of year

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/f7afbc59-5267-491b-a630-593d906927ec" />

### Dosy
- Contributed by [whdlgp](https://github.com/whdlgp)

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/eaca78b9-157f-4a10-95be-5649e12a60d6" />

### Cyber
- Contributed by [cbnathanael](https://github.com/cbnathanael)

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/89117e39-9098-45ef-a6b3-19d9e4ca00a6" />

### Station
- Made by Szybet
- Simple, visible from the distance, when your watchy becoms a stationary clock, bottom bar is battery
<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/400fd3ab-82fe-432d-89b0-cbdeb7f79676" />

#### Shades
- Made by Szybet
- A minimal example of the `wfmOne` watchface manager, for reference for other watchface creators

![image](https://github.com/user-attachments/assets/69d33953-28cf-4f21-b30f-6da5a6b82618)

#### Analog sharp
- Made by Szybet
- A minimal example of the `wfmTwo` watchface manager, for reference for other watchface creators

![image](https://github.com/user-attachments/assets/de97eaa6-3ebb-4b40-bc36-1a946ab838dd)

## GSR Watchfaces
Because there are many awesome watchfaces people want to use, but people who can port them prefer to create their own designs, a GSR compatibility layer for InkWatchy was created, however this method has some drawbacks:
- Due to their writing methods, which update every minute, these watchyGSR watchfaces will result in poorer battery life compared to native inkwatchy watchfaces that _intelligently_ determine what needs to be rewritten
- No support for Yatchy lp core for now
- General worse quality (For example, weather works partially only, because they all use openweather api, but inkwatchy uses open meteo, which doesn't require an API key or payment)
- The code used in them is worse in many aspects (no hard feelings to anyone, that's subjective)

That's why at default they are all disabled, to enable them switch `GSR_WATCHFACES` to `1` and the invidual watchfaces too. Also, if you want to contribute a **new watchface** (Old ones are fine), port it to the native inkwatchy system. It's not that hard and it's worth it.

**Credits to the creators**, more info **can be found in `config.h`**

### Starfield
![image](https://github.com/user-attachments/assets/5535f2e4-dfac-4caf-9914-be94cc295805)

### Classics, Basics
![image](https://github.com/user-attachments/assets/7093464e-d8e8-4a1b-915e-1806a59f4b88)

### Classics, 7SEG
![image](https://github.com/user-attachments/assets/4c836bc0-ecc5-44d8-a625-ca866b325973)

### Classics, DOS
![image](https://github.com/user-attachments/assets/b2b93b9c-4494-450b-ae15-f84bb39402ab)

### Classics, POKE
![image](https://github.com/user-attachments/assets/78007144-13ff-4c6d-8da5-1c17a8a194f7)

### Classics, Starry
![image](https://github.com/user-attachments/assets/dcf55d0e-23c5-4d49-9c4a-95487f10a0f4)

### Classics, Tetris
![image](https://github.com/user-attachments/assets/1b72cda2-aa99-45d5-b4c0-3179c65f018f)

### Classics, Mac
![image](https://github.com/user-attachments/assets/3b813177-8b14-4789-a281-358d33d16c8e)

### Classics, Mario
![image](https://github.com/user-attachments/assets/d054f5d4-49fc-452b-a6cd-a1404dd68b58)

### Stationary
![image](https://github.com/user-attachments/assets/7f725ee3-37a5-4ab4-a26e-124fa52cf901)
