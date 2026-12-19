<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/ama8mzbrv.css';
import '../../css/g/gyt-bb83d.css';
import '../../css/e/ed8oi9b1h.css';
import '../../css/t/tzesgxbdi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ama8mzbrv"/><path class="gyt-bb83d"/><path class="ed8oi9b1h"/><path class="tzesgxbdi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:emoji-happy-broken" {...props}></Icon>
