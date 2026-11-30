<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/j/jx-v16bsv.css';
import '../../css/n/n7n5facam.css';
import '../../css/s/srjde3olc.css';
import '../../css/i/ib97bsb5f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="jx-v16bsv"/><path class="n7n5facam"/><path class="srjde3olc"/><path class="ib97bsb5f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:settings-2-duotone" {...props}></Icon>
