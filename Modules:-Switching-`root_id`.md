### Switching and Verifying the Root ID Value
#### Step-by-Step Guide

Open your project's root folder in your preferred editor.
1. **Access `build.zig`**: Open the `build.zig` file within the editor.
2. **Wait for Module Collection**: Allow a few seconds for the server to collect all modules from your project.

#### Viewing Current Root ID and Modules
3. **Inspect `build` Function**: Hover over the `build` function as shown below:

```zig
pub fn build(b: *std.Build) void { // $ls root_id [root ID]
//     ^^^^^ -- here
```

This should display current information about the root ID and its associated modules.

#### To View All Roots
Click on "See List of all roots" in the hover popup. Note the number assigned to each root (0-based indexing).

#### Switching Root IDs
Create/Modify the magic comment on the same line as `pub fn build(b: *std.Build) void { // $ls root_id [root ID]`, specifying the new root ID, eg:

```zig
pub fn build(b: *std.Build) void { // $ls root_id 1
```
Re-hover over the build function to confirm that changes have taken effect without needing to save or keep the file open.
