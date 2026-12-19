<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/ey-iqibqg.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/d/dfb_cyqmm.css';
import '../../css/g/g--5l1bnh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ey-iqibqg"/><g class="n52mgrb1s"><path class="dfb_cyqmm"/><path class="g--5l1bnh"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-left-3-twotone" {...props}></Icon>
