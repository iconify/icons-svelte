<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/u/uuuyi9bms.css';
import '../../css/o/o7-ag87sb.css';
import '../../css/l/lchzh2b3u.css';
import '../../css/k/k6u_0bc_m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="uuuyi9bms wm-deco"/><path class="o7-ag87sb wm-deco"/><path class="lchzh2b3u"/><path class="k6u_0bc_m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:castle-blueprint" {...props}></Icon>
