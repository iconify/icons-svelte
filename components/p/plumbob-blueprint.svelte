<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/b/b-fdzdbra.css';
import '../../css/g/g-lwokbtk.css';
import '../../css/r/rtt3o_b2q.css';
import '../../css/u/uekni5bsq.css';
import '../../css/r/rs2oifbza.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="b-fdzdbra wm-deco"/><path class="g-lwokbtk wm-deco"/><path class="rtt3o_b2q wm-deco"/><path class="uekni5bsq"/><path class="rs2oifbza"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:plumbob-blueprint" {...props}></Icon>
