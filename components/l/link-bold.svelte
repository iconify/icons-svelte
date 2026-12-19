<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mknu0pb9x.css';
import '../../css/o/o1ne941xz.css';
import '../../css/v/vww9fmbhd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mknu0pb9x"/><path class="o1ne941xz"/><path class="vww9fmbhd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:link-bold" {...props}></Icon>
