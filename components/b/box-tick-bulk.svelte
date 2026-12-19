<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gn9og97vh.css';
import '../../css/g/g9tl8abyn.css';
import '../../css/p/pp1biabsj.css';
import '../../css/l/lypqwzbtq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gn9og97vh"/><path class="g9tl8abyn"/><path class="pp1biabsj"/><path class="lypqwzbtq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:box-tick-bulk" {...props}></Icon>
