<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/dp56pbc9k.css';
import '../../css/e/efwv9ne7k.css';
import '../../css/o/o075uwb5l.css';
import '../../css/m/mxt2hgb6p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dp56pbc9k"/><path class="efwv9ne7k"/><path class="o075uwb5l"/><path class="mxt2hgb6p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:car-bulk" {...props}></Icon>
