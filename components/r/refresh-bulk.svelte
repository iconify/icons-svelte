<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e7i2wgfga.css';
import '../../css/g/g0vhqbc9v.css';
import '../../css/f/fw3nxqbgq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e7i2wgfga"/><path class="g0vhqbc9v"/><path class="fw3nxqbgq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:refresh-bulk" {...props}></Icon>
