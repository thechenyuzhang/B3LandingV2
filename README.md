# BitByBit.Life · How does a voice companion show it is listening?

I co-founded BitByBit.Life with Hannah Liu. I was CTO and Hannah was CEO, as recorded in [the original team section](index.html#L190-L271). This site introduces the companion we imagined for someone who wants a little room to finish a thought.

![BitByBit.Life landing page](docs/previews/landing.png)

## The pause is part of the interaction

> **Speaker** · “I finally told my manager about the project, and…”
>
> *A few seconds pass.*
>
> **Speaker** · “…she wants me to lead it.”
>
> **Companion** · “What was it like to hear that?”

This fictional exchange makes the timing problem concrete. An immediate answer after “and” could cut the speaker off. Waiting too long after the second sentence could feel like a dropped connection. I would test the timing with both kinds of pause.

This repository preserves the landing page. Its platform, privacy, beta and pricing statements describe the original pitch. The sample exchange illustrates intent. Voice behavior and data handling cannot be evaluated from the page.

<details>
<summary>Preview the page and review template terms</summary>

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/` and follow **Explore** to [the services section](index.html#L128-L188). The page opened in Chromium with remote requests blocked. The check covered layout and did not submit a contact message.

[Assets](assets) include styles, fonts and images. The Stack Lite [template terms](license.txt) require retaining the footer credit and describe permitted use.

</details>
