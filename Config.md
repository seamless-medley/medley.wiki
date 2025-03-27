# Setting up configuration file

   Create a file named `config.yml` in your Medley setup directory (`/Music-Station/medley/config.yml` `/app/config.yml`) and use the following as a template:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/seamless-medley/medley/refs/heads/main/packages/radio/medley-schema.json

# This is for the future use, but must be defined
server:
  port: 3001

db:
  driver: mongodb
  # If using other db url, specify it after `mongodb://`
  url: mongodb://mongo:27017
  database: medley
  connectionOptions:
    auth:
      username: root
      password: example

stations:
  default:
    name: My Station
    description: Various genres
    musicCollections:
      brokenhearted:
        description: Broken Hearted
        paths:
            - /data/musics/brokenhearted
      chill:
        description: Chill
        paths:
            - /data/musics/chill
      lonely:
        description: Lonely
        paths:
          - /data/musics/lonely
      lovesong:
        description: Love Song
        paths:
          - /data/musics/lovesong
      joyful:
        description: Joyful
        paths:
            - /data/musics/joyful
      upbeat:
        description: Upbeat
        paths:
            - /data/musics/upbeat
      new-released:
        description: New Released
        paths:
          - /data/musics/new-released
        disableLatch: true
        noFollowOnRequest: true
      thai:
        auxiliary: true
        description: Thai
        paths:
            - /data/musics/thai

    profiles:
      default:
        name: Default profile
        intros:
          - /data/drops/intros
        requestSweepers:
          - /data/drops/request_sweepers

        sequences:
          # Randomly select this crate to play tracks from `new-released`, limited by one of [1, 1, 1, 2]
          - chance: random
            collections:
              - id: new-released
            limit:
              by: one-of
              list: [1, 1, 1, 2]

          # This crate always play up to 2 tracks from `joyful`
          - collections:
              - id: joyful
            limit:
                by: upto
                upto: 2

          # This crate has 2/6 chance of being selected, play 1-2 tracks from `upbeat`
          - chance:
              yes: 2
              no: 4
            collections:
              - id: upbeat
            limit:
              by: range
              range:
                min: 1
                max: 2

          # This crate always play 2-3 tracks from `chill`
          - collections:
              - id: chill
            limit:
              by: range
              range:
                min: 2
                max: 3

          # This crate always play up to 2 tracks from `lovesong`
          - collections:
              - id: lovesong
            limit:
              by: upto
              upto: 2

          # A compound crate, always play a track from either `lonely` or `brokenhearted` (with weights)
          - collections:
            - id: lonely
              weight: 1
            - id: brokenhearted
              weight: 0.5
            limit:
              by: upto
              upto: 1

          # This crate always play 1-2 tracks from `brokenhearted`
          - collections:
              - id: brokenhearted
            limit:
              by: range
              range:
                min: 1
                max: 2

          # This crate always play 1-2 tracks from `lonely`
          - collections:
              - id: lonely
            limit:
              by: range
              range:
                min: 1
                max: 2

          # This crate always play upto 2 tracks from `lovesong`
          - collections:
              - id: lovesong
            limit:
              by: upto
              upto: 2

          # This crate has 1/2 chance of being selected, play upto 2 tracks from `chill`
          - chance:
              yes: 1
              no: 1
            collections:
              - id: chill
            limit:
              by: upto
              upto: 2

        sweeperRules:
          - to:
              - lonely
              - brokenhearted
            path: /data/drops/jingles/to_blue

          - from:
              - lonely
              - brokenhearted
            to:
              - lovesong
              - chill
            path: /data/drops/jingles/blue_to_easy

          - from:
              - lonely
              - brokenhearted
            to:
              - upbeat
              - joyful
            path: /data/drops/jingles/blue_to_up

          - to:
              - upbeat
              - joyful
            path: /data/drops/jingles/to_up

          - from:
              - upbeat
              - joyful
            path: /data/drops/jingles/from_up

          - to:
              - new-released
            path: /data/drops/jingles/fresh

automatons:
  medley:
    botToken: 'YOUR_DISCORD_BOT_TOKEN'
    clientId: 'YOUR_DISCORD_CLIENT_ID'
```

## Detailed explanation of the configuration:

- Server

    You can specify the port on which the server will run. The default is `3001`. *Only used for future use.*

- Database
    
    The MongoDB url and credentials.

    - `driver`: The database driver to use. Currently, only `mongodb` is supported.
    - `url`: The MongoDB connection string. If you're using Docker, you can use the default MongoDB service name (`mongo`) as the host.
    - `database`: The name of the database to use. You can change this if you want to use a different database name.

- Stations

    The `stations` object is a key/value pair for constructing radio stations. Each key represents a unique station, and its value contains the station's configuration.

    ```yaml
    stations:
    default:
        name: My Station
        description: Various genres
        musicCollections:
        # ... collections defined here ...
        profiles:
        # ... profiles defined here ...
    ```

    - You can define multiple stations by adding more key/value pairs under `stations`.
    - Each station has its own set of music collections and profiles.

    - ## Music Collections

        Within each station, `musicCollections` defines the available music categories:

        ```yaml
        musicCollections:
        brokenhearted:
            description: Broken Hearted
            paths:
            - /data/musics/brokenhearted
        # ... other collections ...
        ```

        - Each collection corresponds to a subdirectory in your music folder.
        - You can set special properties for collections

    - ## Profiles

        Each station can have multiple `profiles`, which define how the music collections are played and transitioned:

        ```yaml
        profiles:
        default:
            name: Default profile
            intros:
            - /data/drops/intros
            requestSweepers:
            - /data/drops/request_sweepers
            sequences:
            # ... sequences defined here ...
            sweeperRules:
            # ... sweeper rules defined here ...
        ```

        - Profiles allow for different playback behaviors that users can select.
        - Each profile defines its own set of sequences and sweeper rules.

        - ## Sequences

            The `sequences` array in each profile describes the order of playback and how many tracks should be played for each sequence step:

            ```yaml
            sequences:
            - chance: random
                collections:
                - id: new-released
                limit:
                by: one-of
                list: [1, 1, 1, 2]
            # ... other sequences ...
            ```

            - Each sequence can have a `chance` of being selected, allowing for variety in playback.
            - `collections` specifies which music collection(s) to choose from.
            - `limit` defines how many tracks to play.

            ### See Template config for more examples

        - ## Sweeper Rules (optional)

            Sweeper rules define transitions between music collections using jingles or drops. These rules are optional but can enhance the listening experience by adding smooth transitions.

            ```yaml
            sweeperRules:
                - from:
                        - lonely
                        - brokenhearted
                    to:
                        - lovesong
                        - chill
                    path: /data/drops/jingles/blue_to_easy

                - from:
                        - lonely
                        - brokenhearted
                    to:
                        - upbeat
                        - joyful
                    path: /data/drops/jingles/blue_to_up

                - to:
                        - upbeat
                        - joyful
                    path: /data/drops/jingles/to_up

                - from:
                        - upbeat
                        - joyful
                    path: /data/drops/jingles/from_up

                - to:
                        - new-released
                    path: /data/drops/jingles/fresh
            ```

            - `from`: Specifies the source music collections for the transition.
            - `to`: Specifies the target music collections for the transition.
            - `path`: The file path to the jingle or drop to be played during the transition.

            You can define as many sweeper rules as needed to customize transitions between collections.

- ## Automatons
    
    The `automatons` object is used to configure the Medley Discord bot. You can specify the bot token and client ID here:

    ```yaml
    automatons:
        medley:
            botToken: 'YOUR_DISCORD_BOT_TOKEN'
            clientId: 'YOUR_DISCORD_CLIENT_ID'
            owners:
                - 'YOUR_DISCORD_USER_ID'
                - '...'

    ```

    - `botToken`: The token for your Discord bot. You can get this from the Discord Developer Portal.
    - `clientId`: The client ID for your Discord bot. You can also get this from the Discord Developer Portal.
    - `owners`: A list of Discord user IDs that are allowed to use the bot's admin commands. This is optional but recommended for security purposes.