<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gjfp-kbxd.css';
import '../../css/f/fgy8c7p-k.css';
import '../../css/f/fz5-occ6b.css';
import '../../css/t/tp7t1acre.css';
import '../../css/m/musrxybyj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gjfp-kbxd wm-k"/><path class="fgy8c7p-k wm-k"/><path class="fz5-occ6b wm-a"/><path class="tp7t1acre wm-a"/><path class="musrxybyj wm-shine"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:chili-duo" {...props}></Icon>
