<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/n/ny7p50b8p.css';
import '../../css/f/fs5pnw42y.css';
import '../../css/s/s7vckab4f.css';
import '../../css/r/rmccdy1jv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ny7p50b8p"/><path class="fs5pnw42y"/><path class="s7vckab4f"/><path class="rmccdy1jv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:judge-bold" {...props}></Icon>
