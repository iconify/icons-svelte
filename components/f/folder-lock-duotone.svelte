<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dc9bleb3q.css';
import '../../css/r/rp-kxr_2f.css';
import '../../css/e/e5ui2keut.css';
import '../../css/g/gp22g1bhv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dc9bleb3q"/><path class="rp-kxr_2f"/><path class="rp-kxr_2f"/><path class="e5ui2keut"/><path class="gp22g1bhv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-lock-duotone" {...props}></Icon>
