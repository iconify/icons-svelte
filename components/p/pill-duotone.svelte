<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/t/t4i9t5bbj.css';
import '../../css/p/pvdt09tve.css';
import '../../css/s/saa-03boh.css';
import '../../css/b/bkm1c3muz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="t4i9t5bbj"/><path class="pvdt09tve"/></g><path class="saa-03boh"/><path class="bkm1c3muz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:pill-duotone" {...props}></Icon>
