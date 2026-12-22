<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/w/w-9ok5yel.css';
import '../../css/t/tt3et8b5w.css';
import '../../css/g/gygz1-b_c.css';
import '../../css/h/hvhqlg-dv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="w-9ok5yel"/><path class="tt3et8b5w"/><path class="gygz1-b_c"/><path class="hvhqlg-dv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:carrot" {...props}></Icon>
