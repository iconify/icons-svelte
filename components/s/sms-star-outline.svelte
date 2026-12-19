<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/ra99p_der.css';
import '../../css/l/lyw5ijy4a.css';
import '../../css/t/todlbhblq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ra99p_der"/><path class="lyw5ijy4a"/><path class="todlbhblq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sms-star-outline" {...props}></Icon>
