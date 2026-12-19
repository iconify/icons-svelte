<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i5v-5xbjr.css';
import '../../css/s/s8-0jobka.css';
import '../../css/v/vrwp6ubgm.css';
import '../../css/u/uhylgybmb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i5v-5xbjr"/><path class="s8-0jobka"/><path class="vrwp6ubgm"/><path class="uhylgybmb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:percentage-circle-broken" {...props}></Icon>
