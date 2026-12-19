<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/a/ae9yjihfn.css';
import '../../css/d/djky4cbkr.css';
import '../../css/c/c0k1k_b-f.css';
import '../../css/v/vp02fwe-w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="ae9yjihfn"/><path class="djky4cbkr"/></g><path class="c0k1k_b-f"/><path class="vp02fwe-w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:mirror-duotone" {...props}></Icon>
