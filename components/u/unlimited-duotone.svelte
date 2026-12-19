<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/a/anvbe78wv.css';
import '../../css/y/ylz5aut-d.css';
import '../../css/a/a_iqcq3nv.css';
import '../../css/c/cvf0-s3jv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="anvbe78wv"/><path class="ylz5aut-d"/><path class="a_iqcq3nv"/></g><path class="cvf0-s3jv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:unlimited-duotone" {...props}></Icon>
