his post highlights two upcoming features that you can try out right now. The features are still being finalized and tested by developers, but you can try them out right now. We hope these features will be released in the next few releases.

    WebRender Layer Compositor

    [Mentioned in this post](https://www.reddit.com/r/firefox/comments/1nc6rmq/layer_compositor_is_enabled_for_webrender_on/). Here is some description from Google [link 1](https://docs.google.com/document/d/18wX75CqPIdFAk0W4Je5q_4FZZzLHtbBJsdp6Y7o80xM/edit?pli=1&tab=t.0), [link 2](https://docs.google.com/document/d/1SQLpUG2FURAc6w93tqx_HmWFD52fJR7ZOEwDu4CIf_0/edit?tab=t.0#heading=h.xhyyya6j2w34)

gfx.webrender.layer-compositor - set it to true,

Enjoy a fast and smooth YouTube homepage and subscription page. Check for proper functionality on the about:support page, Graphics - Compositing.

2. zero copy for AMD to avoid unnecessary CPU load

media.wmf.zero-copy-nv12-textures-force-enabled - set it to true,

For those who have an AMD graphics card. Planned for the next few releases. Warning: May not be compatible with older hardware 5+ If Zero-Copy does not work in your case (desynch, video stuttering, "Copy" graph is still filling up) - it is best to turn it off.

3. If your hardware doesn't support the AV1 codec - Here's a workaround for those who still can't get it working.

You can disable it globally - media.av1.enabled - set to false.
After this, YouTube will primarily use VP9. Other sites will no longer support av1.

On Windows, you can check hardware acceleration in Task Manager. You should see something like this during video playback after making these changes. The "Video Codec" graph must be filled in, but "Copy" on the contrary must not.
r/firefox - Task Manager - GPU
Task Manager - GPU

4. A large number of browser add-ons
If YouTube is still lagging: You should try removing all add-ons except uBlock Origin with full access rights to websites (Access your data for all websites). Try opening YouTube in a private window. If it works quickly, that's where the problem was. Disable add-ons one by one until you find the cause.

What do you think, please write. Did this help you?

So, what to do in brief
gfx.webrender.layer-compositor - set it to true,
media.wmf.zero-copy-nv12-textures-force-enabled - set it to true, See the warning description above. Turn it off if video stuttering.
media.av1.enabled - set to false (optional).

update 27.11.2025, Based on the request for these changes, I used my chatgpt skills to show how it could look in our dreams.
r/firefox - Firefox is getting ready to make YouTube fast again. You can try it now.