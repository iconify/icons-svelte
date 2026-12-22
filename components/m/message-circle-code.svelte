<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/m/moyyb3b3i.css';
import '../../css/r/radwjzd5a.css';
import '../../css/i/izclftb0c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="moyyb3b3i"/><path class="radwjzd5a"/><path class="izclftb0c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:message-circle-code" {...props}></Icon>
