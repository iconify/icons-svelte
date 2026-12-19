<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/s/sx1i-hblh.css';
import '../../css/y/yu6e47bgq.css';
import '../../css/l/l5mwb2bji.css';
import '../../css/l/lxim3op6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="sx1i-hblh"/><path class="yu6e47bgq"/></g><path class="l5mwb2bji"/><path class="lxim3op6b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bluetooth-rectangle-duotone" {...props}></Icon>
