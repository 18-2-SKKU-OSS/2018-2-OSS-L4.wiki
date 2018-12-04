# Commands
이 문서는 MusicBot에 사용되는 명령어를 설명해놓았습니다. Private message로 MusicBot에게 명령어를 보내면 정상적으로 작동하지 않습니다. 모든 명령어는 사용자가 설정한 문자로 시작합니다. 이 페이지는 해당 문자가 기본 설정인 !라고 가정하고 설명하고 있습니다. 반드시 필요한 파라미터는 <와 >로 감싸여 있고 선택적인 파라미터는 [와 ]로 감싸여져 있습니다.

## 기본
* `!help [command]` - 명령어의 목록이나 특정 명령어의 정보를 출력합니다.
* `!play <URL/query>` - 음악을 특정한 URL이나 쿼리의 결과로부터 플레이합니다? Plays audio from a specific URL or searches for a query on YouTube and queues the first result.
* `!queue` - 재생 목록을 표시합니다.
* `!np` - 현재 재생중인 음악을 표시합니다.
* `!skip` - 현재 재생중인 음악을 스킵할 지 투표합니다. 필요한 찬성 비율은 config 파일에서 설정할 수 있습니다. 봇의 주인은 `!skip f`로 즉시 스킵할 수 있습니다.
* `!search [service] [#] <query>` - Searches a specific service (default: YT) for a query and returns the first few results (default: 3, limit: 10). The user can then select from the results if they want to add any to the queue.
* `!shuffle` - 재생 목록을 섞습니다.
* `!clear` - 재생 목록을 초기화합니다.
* `!pause` - Pauses the current media.
* `!resume` - Resumes the current media
* `!volume [number]` - Sets the volume of the bot for everyone. Should be a number between 1 and 100. Can be relative (e.g +10 to add 10 to current volume). If no parameter is given, it will display the current volume.
* `!summon` - Connects the bot to your current voice channel, if it has permission.
* `!clean <number>` - Searches through the number of messages given and deletes those that were sent by the bot, effectively cleaning the channel. If the bot has Manage Messages on the server, it will delete user command messages too, like !play.
* `!blacklist <status> <@user1>... `- Add or remove users from the blacklist. Blacklisted users cannot use any bot commands. This overrides any permissions settings set in the permissions file. The owner cannot be blacklisted. Multiple users can be specified in the command. Users must be @mentioned. Status should be either +, -, add, or remove.
DEPRECATED !id [@user] - Prints the user’s ID in the chat, or prints the ID of the specified user. User must be @mentioned if not yourself.
## DEPRECATED
* `!listids` - Sends a message to the user with a list of all of the IDs on the server, so that permissions and such can be configured.
* `!perms` - Sends a message to the user with their bot permissions.
* `!stream <url>` - Streams a URL. This can be a Twitch, YouTube, etc livestream, or a radio stream. This feature of the bot is experimental and may have some issues.
* `!save` - Saves the current song to the autoplaylist.
* `!karaoke` - Enables karaoke mode in a server. During karaoke mode, only users with the BypassKaraokeMode permission can queue music.
## 관리자용
* `!joinserver` - Provides the URL that can be used to add the bot to another server. This command is always restricted to the owner of the bot.
* `!pldump <playlist>` - Collects URLs from a YouTube playlist or Soundcloud set and dumps them into a text file that can be copied into the autoplaylist.
* `!setavatar [url]` - Changes the bot’s avatar to the specified URL or uploaded image. A URL does not need to be specified if an image is uploaded with the command as the message (comment).
* `!setname <name>` - Changes the bot’s Discord username (not nickname). Discord limits these changes to 2/hr.
* `!setnick <nick>` - Changes the bot’s nickname on a server, if it has permission to do so.
* `!disconnect` - Disconnects the bot from the voice channel.
* `!restart` - Restarts the bot.
* `!shutdown` - Shuts down the bot and terminates the process.
* `!option <option> <y/n>` - Changes a config option without restarting the bot for the current session. Run !help option for info.
* `!remove <number>` - Removes a song from the queue by its numbered position. Use !queue to find out song positions.
## 개발자
These commands are intended for people who know how Python works and/or developers of the bot. As such, they are restricted behind additional permissions that must be granted in the options file. Please do not run any of these commands unless you are absolutely sure that you are aware what you are doing and the potential consequences, as they can be very dangerous.

* `!breakpoint` - 디버깅 breakpoint를 활성화합니다.
* `!objgraph [func]` - 오브젝트 그래프를 리턴합니다.
* `!debug` - 임의의 코드를 평가합니다. 이 명령어는 굉장히 위험한 명령어이니 사용에 주의하십시오.