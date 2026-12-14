# Igor Yakushev

I write about search, AI agents and robotics on my [engineering blog](https://igor-ya.com/). [Блог на русском](https://igor-ya.ru/).

I like tests where you can tell what happened without asking the model. If I ask a music player to skip one song and it says “Done”, I want to know which track is playing.

## Try an experiment

- [Two agents pass 75% of their tests. Who gets the skip button?](https://igor-ya.com/posts/pass-at-k-vs-pass-power-k/) Move a single failure in the [interactive calculator](https://huggingface.co/spaces/ykshv/agent-reliability) and watch a score double while the player gets worse at skipping songs.
- [Why is the video two seconds behind if the model takes 100 ms?](https://igor-ya.com/posts/physical-ai-vla-frame-latency/) Change the frame rate, compare two queue strategies and repeat the measurements with FFmpeg.
- [When should a search agent stop looking?](https://igor-ya.com/posts/agentic-rag-second-pass-hotpotqa/) A second retrieval step helped overall. On comparison questions it recovered five pairs of sources and lost 410.

## Projects

- [Rula](https://github.com/ykshv/rula) is a voice avatar that runs locally. [Three dots and a single ellipsis](https://igor-ya.com/posts/on-prem-voice-agents/) made it wait different amounts of time for me to finish a sentence.
- [Rokid Physical AI](https://github.com/ykshv/rokid-physical-ai) connects smart glasses to a robot gateway. The [architecture notes](https://ykshv.github.io/rokid-physical-ai/architecture/) explain what happens if the scene changes while someone is approving an action.
