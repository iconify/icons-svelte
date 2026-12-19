<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tzm0ebcag.css';
import '../../css/i/icu8s--qx.css';
import '../../css/n/npexi2b6w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tzm0ebcag"/><path class="icu8s--qx"/><path class="npexi2b6w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-down-2-broken" {...props}></Icon>
