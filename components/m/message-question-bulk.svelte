<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/d0_dalq6s.css';
import '../../css/l/lwz3h7bih.css';
import '../../css/r/rpryogb2j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d0_dalq6s"/><path class="lwz3h7bih"/><path class="rpryogb2j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-question-bulk" {...props}></Icon>
