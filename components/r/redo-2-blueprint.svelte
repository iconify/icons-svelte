<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/t/tsa0s0bak.css';
import '../../css/h/hzf8r5brw.css';
import '../../css/g/gsojxl4iq.css';
import '../../css/c/c6ih25bxb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="tsa0s0bak wm-deco"/><path class="hzf8r5brw wm-deco"/><path class="gsojxl4iq"/><path class="c6ih25bxb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:redo-2-blueprint" {...props}></Icon>
