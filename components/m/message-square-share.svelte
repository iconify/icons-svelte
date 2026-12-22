<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/g/g_x9biq1v.css';
import '../../css/c/c-wgbjt8k.css';
import '../../css/d/dpj56bcej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="g_x9biq1v"/><path class="c-wgbjt8k"/><path class="dpj56bcej"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:message-square-share" {...props}></Icon>
