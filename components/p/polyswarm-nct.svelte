<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/d/dzm35u03a.css';
import '../../css/i/id0xiebyv.css';
import '../../css/a/aj3d9774k.css';
import '../../css/t/tng6p6b2k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="dzm35u03a"/><path class="id0xiebyv"/><path class="aj3d9774k"/><path class="tng6p6b2k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:polyswarm-nct" {...props}></Icon>
