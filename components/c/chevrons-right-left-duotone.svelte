<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/u41cjrb_g.css';
import '../../css/q/q44bdobpm.css';
import '../../css/z/zyf91tbbk.css';
import '../../css/z/z5_hwhnru.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="u41cjrb_g"/><path class="q44bdobpm"/><path class="zyf91tbbk"/><path class="z5_hwhnru"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chevrons-right-left-duotone" {...props}></Icon>
