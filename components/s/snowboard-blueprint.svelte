<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/i/ia0z9hs5h.css';
import '../../css/z/zx13jzp5g.css';
import '../../css/b/bg4wyxsuo.css';
import '../../css/u/ulertzb6d.css';
import '../../css/h/hqq4eabaa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="ia0z9hs5h wm-deco"/><path class="wm-deco zx13jzp5g"/><path class="bg4wyxsuo wm-deco"/><path class="ulertzb6d wm-k"/><path class="hqq4eabaa wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:snowboard-blueprint" {...props}></Icon>
