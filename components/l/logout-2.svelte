<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pvwol9bvc.css';
import '../../css/i/ifwzj7yms.css';
import '../../css/o/o8vvx-uyt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pvwol9bvc"/><path class="ifwzj7yms"/><path class="o8vvx-uyt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:logout-2" {...props}></Icon>
