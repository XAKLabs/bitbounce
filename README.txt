BIT BOUNCE - itch.io WebAssembly source

This is the Pygbag-compatible source for the supplied BIT BOUNCE Pygame game.

On Windows:
  py -m pip install --upgrade pygbag
  py -m pygbag --archive --ume_block=0 .

Pygbag creates build/web.zip. Upload THAT web.zip to itch.io as an HTML game and enable browser play.

The source intentionally keeps the game loop async and yields with await asyncio.sleep(0) every frame, as required by Pygbag.
