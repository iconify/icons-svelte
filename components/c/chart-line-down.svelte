<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g_-es-bee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g_-es-bee"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-line-down" {...props}></Icon>
