<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/h/ht7k1bb5p.css';
import '../../css/y/yzxtjfbcv.css';
import '../../css/e/eiirq3bmx.css';
import '../../css/u/u-0m9ab5y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="ht7k1bb5p"/><path class="yzxtjfbcv"/></g><path class="eiirq3bmx"/><path class="u-0m9ab5y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:diagram-duotone" {...props}></Icon>
