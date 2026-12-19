<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s9z-8wbqj.css';
import '../../css/e/e3oreloov.css';
import '../../css/e/evt_g4bsk.css';
import '../../css/o/oc3-51bay.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s9z-8wbqj"/><path class="e3oreloov"/><path class="evt_g4bsk"/><path class="oc3-51bay"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ticket-star-broken" {...props}></Icon>
