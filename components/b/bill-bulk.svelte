<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/h4m2u_b5u.css';
import '../../css/v/v3rbmqb6i.css';
import '../../css/o/onbg27h9p.css';
import '../../css/d/doqmoib-i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="h4m2u_b5u"/><path class="v3rbmqb6i"/><path class="onbg27h9p"/><path class="doqmoib-i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bill-bulk" {...props}></Icon>
