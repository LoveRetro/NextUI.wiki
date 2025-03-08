I just felt like writing this down in case anyone cares! :D

So, yeah, I’m that person who owns way too many cheap retro handhelds—either because there’s always something that just isn’t quite right, or maybe I just love tinkering with them. Who knows?

One device that always caught my interest was the TrimUI Brick. Everyone kept talking about how premium it felt, and that really piqued my curiosity. But what sealed the deal for me was a video—I think it was from Retro Game Corps (an amazing guy to follow for anything retro handheld related). He pointed out the Brick’s unconventional D-pad, which doesn’t use the standard rubber membrane like most controllers. Instead, it has the same type of switches under it as the face buttons.

At first, I was skeptical. This setup doesn’t replicate the feel of Game Boy or GBA D-pads at all. But then I realized—I don’t think I’ve ever seen a controller use this method, apart from arcade sticks. That alone made me curious enough to order one.

And I have to say—it’s the best D-pad I’ve ever used. Sure, it doesn’t feel like a classic retro controller, but it’s so much more responsive. I never miss a Hadouken, and diagonal inputs are perfectly distinct. There’s a clear difference between pressing right and pressing right + up simultaneously. It makes me wonder why more controller manufacturers don’t use switches for D-pads—it genuinely improves precision with no real downsides.

Anyway, back to the Brick itself. I tried all the available firmware options, and they were all great! But I quickly realized that the more advanced ones, packed with features, were actually distracting me from playing. I’d spend days browsing templates, tweaking settings, perfecting performance, and organizing box art—only to find myself endlessly scrolling through ROM lists instead of actually playing games. I’d try a game for a minute, then back out and move on to the next interesting-looking screenshot. The one thing I wasn’t doing was, well, playing.

That’s why I never paid much attention to MinUI—it looked way too basic to me. Why settle for a simple text menu when you could have a fully animated, colorful UI with the same effort?

Then came my LED Control app. At the time, none of the available OSes had a way to control the Brick’s LEDs, so I made an app for it. It was really well received and eventually became the go-to standard for LED control on TrimUI devices. Super cool! Initially, I wasn’t focused on getting it to work with MinUI, but people kept asking, so I finally installed MinUI just for that purpose.

And that’s when I realized why people love MinUI.

The whole system is designed to make you just play games. No distractions, no endless tweaking—just pick a game and play. But there was one issue that really stood out to me: MinUI doesn’t sync games to the screen’s refresh rate. Instead, it runs everything at its original core speed, which results in small but noticeable stutters. While some people might not notice, I’m really sensitive to this kind of thing, and it completely took me out of the experience.

At first, I assumed there was a setting in the underlying RetroArch to fix this. But then I went down a rabbit hole and discovered that MinUI doesn’t even use RetroArch—it directly integrates Libretro cores, similar to how RetroArch does. In other words, MinUI isn’t a menu system running on top of RetroArch—it is RetroArch.

For context, RetroArch is a frontend—it’s essentially a menu system that uses the Libretro framework to run emulation. Most OSes use RetroArch because it allows launching games directly via command-line arguments. But really, it’s just one menu system launching another. That’s why most OSes let you pull up the RetroArch menu while in-game—once a game is running, the OS steps aside and lets RetroArch take over, and when you quit, you go back to the OS menu. They’re not actually integrated.

MinUI, on the other hand, is built entirely around its own custom integration of Libretro cores. When you’re playing a game in MinUI, you never actually leave the OS—it’s all still part of the same system. That’s why MinUI’s in-game menus look and feel consistent with the rest of the OS. This is a huge advantage because it creates a seamless, console-like experience where everything is designed to work together. Instead of overwhelming users with endless settings, MinUI can simply optimize everything for the specific hardware, making sure it just works.

Unfortunately, this is where MinUI fell short. Instead of syncing emulation to the device’s screen, it ran games at their original speeds, which caused visible stuttering. If a game’s frame output didn’t match the screen’s refresh rate, frames would either be doubled or skipped, leading to choppy motion. Not great.

So, I took a deep dive into Libretro, learned how it worked, and rewrote this part of MinUI’s code to get games running properly synced. Finally, I could enjoy MinUI without stutters.

Originally, I planned to submit my fixes back to MinUI as a pull request and move on with my life. But to my surprise, they rejected my PR. They weren’t interested in testing such core changes across all their supported devices, and they didn’t even look at my code. That was that.

But I figured—surely, other people would appreciate my fixes, right? So, I released my own fork of MinUI, just to share my improvements with others. To my surprise, the response was way bigger than I expected. People loved the game speed fix, and from there, I started thinking—if people appreciate this, what else can I improve? And that’s how my project was born. Over time, I kept adding fixes and improvements, and eventually, it became its own thing.

And that’s how NextUI came to be!

We're moving slightly away from the pure simplicity of MinUI, but the goal is to strike a balance—keeping the clean, minimal feel while still offering more features like other operating systems. The idea is to provide everything a user might need without being distracting, so the focus remains on gaming. Hope that makes sense haha. 