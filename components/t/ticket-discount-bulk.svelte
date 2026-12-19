<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/o/of0s7bzgq.css';
import '../../css/m/m-plg0-nm.css';
import '../../css/t/trbw70b6n.css';
import '../../css/d/dul3lacnj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="of0s7bzgq"/><path class="m-plg0-nm"/><path class="trbw70b6n"/><path class="dul3lacnj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ticket-discount-bulk" {...props}></Icon>
