<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/uhvf3641p.css';
import '../../css/b/bmc18_9-b.css';
import '../../css/w/wpw_hx-nb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uhvf3641p"/><path class="bmc18_9-b"/><path class="wpw_hx-nb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:shield-remove" {...props}></Icon>
