<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hc2xk08sw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hc2xk08sw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-triangle-up" {...props}></Icon>
