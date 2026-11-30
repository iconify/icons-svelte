<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/atwyfkbcw.css';
import '../../css/l/lntmlsbgf.css';
import '../../css/u/u_yk9hb_v.css';
import '../../css/j/j6tc-lboc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="atwyfkbcw"/><path class="lntmlsbgf"/><path class="u_yk9hb_v"/><path class="j6tc-lboc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:corner-up-left-duotone" {...props}></Icon>
