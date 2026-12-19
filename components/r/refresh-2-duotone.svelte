<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/k/kqa4nvb3l.css';
import '../../css/a/ajqyr5bfr.css';
import '../../css/e/eqb3ucbll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="kqa4nvb3l"/><path class="ajqyr5bfr"/></g><path class="eqb3ucbll"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:refresh-2-duotone" {...props}></Icon>
