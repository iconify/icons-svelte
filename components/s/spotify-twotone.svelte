<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/e/ey-iqibqg.css';
import '../../css/e/ek-xpbe1w.css';
import '../../css/e/ezga9pbcc.css';
import '../../css/i/if7nvsbde.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="ey-iqibqg"/><path class="ek-xpbe1w"/><path class="ezga9pbcc"/><path class="if7nvsbde"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:spotify-twotone" {...props}></Icon>
