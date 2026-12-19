<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/c/cw6dr933h.css';
import '../../css/k/kmjk06qff.css';
import '../../css/e/ey-iqibqg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><g class="n52mgrb1s"><path class="cw6dr933h"/><path class="kmjk06qff"/></g><path class="ey-iqibqg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:litecoin-ltc-twotone" {...props}></Icon>
