<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/e/ekis3tbxk.css';
import '../../css/t/t3p3g8b2g.css';
import '../../css/j/jfoy63bxk.css';
import '../../css/z/z8k2qbcrz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="ekis3tbxk"/><path class="t3p3g8b2g"/></g><path class="jfoy63bxk"/><path class="z8k2qbcrz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:happyemoji-duotone" {...props}></Icon>
