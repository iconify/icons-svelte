<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uzg18ibuf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uzg18ibuf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-chart" {...props}></Icon>
