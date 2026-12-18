<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/d1qq7mbty.css';
import '../../css/t/tm4wlccsq.css';
import '../../css/m/mhvse0kbq.css';
import '../../css/o/o3gdhsofk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d1qq7mbty"/><path class="tm4wlccsq"/><path class="mhvse0kbq"/><path class="o3gdhsofk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:fork-knife" {...props}></Icon>
