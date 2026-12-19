# Long Command Examples

For multiline POSIX shell commands, start with the command and subcommand.
Indent continuing lines by two spaces and end each except the last with a
backslash. Keep an option and its value on the same line. Leave command,
subcommand, and option names unquoted. Use single quotes for literals and
double quotes for shell expansions. Use the official long option name when
an equivalent exists.

## Docker

Put the image on its own line,
then show the arguments passed to the container. Use `--volume './:/work:rw'`
when mounting the entire current directory read-write at `/work`. Preserve
the intended source, destination, and access mode for other mounts.

From a scratch directory containing `input.txt`, use the
[BusyBox Docker Official Image](https://hub.docker.com/_/busybox) to copy
it to `output.txt`:

```sh
docker run \
  --rm \
  --volume './:/work:rw' \
  --workdir '/work' \
  'docker.io/library/busybox:1.37.0-glibc' \
  cp \
  'input.txt' \
  'output.txt'
```

## FFmpeg

Keep input and output options in their original order, and put the output
path on its own line.

With [FFmpeg's `libopus` encoder](https://ffmpeg.org/ffmpeg-codecs.html#libopus),
extract audio from `input.mp4` as Opus in an Ogg file:

```sh
ffmpeg \
  -i 'input.mp4' \
  -vn \
  -codec:a 'libopus' \
  'output.ogg'
```
