<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/tyzhd2b9o.css';
import '../../css/v/vcgi5yb7x.css';
import '../../css/h/hn7udwb4m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tyzhd2b9o"/><path class="vcgi5yb7x"/><path class="hn7udwb4m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:clock-bold" {...props}></Icon>
