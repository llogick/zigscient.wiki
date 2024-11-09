### How to switch/verify `root_id` value

Open the root folder of your project in editor

Open `build.zig`

Wait a few seconds for the server to collect modules

Hover over the `build` fn, ie

```zig
pub fn build(b: *std.Build) void { // $ls root_id 1
//     ^^^^^ -- here
```

It should display information about the current root_id and it's modules

Click `See List of all roots`

Note the number/root_id (0 based)

Create/Modify the magic comment and hover over the `build` fn to verify the change has taken effect (doesn't require saving or keeping the file open).