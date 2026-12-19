<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/r/r5wht8boq.css';
import '../../css/z/z1-1ytb1l.css';
import '../../css/g/g7faa2bnd.css';
import '../../css/f/f1xqzkk3e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="r5wht8boq"/><path class="z1-1ytb1l"/></g><path class="g7faa2bnd"/><path class="f1xqzkk3e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:grid-9-duotone" {...props}></Icon>
