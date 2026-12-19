<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/t/t8cxkfbkx.css';
import '../../css/u/u4q1k-bor.css';
import '../../css/h/heq0q4a3l.css';
import '../../css/w/wzmre3tqm.css';
import '../../css/l/l1wuspkcb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="t8cxkfbkx"/><path class="u4q1k-bor"/><path class="heq0q4a3l"/><path class="wzmre3tqm"/><path class="l1wuspkcb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sms-edit-broken" {...props}></Icon>
