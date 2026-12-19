<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kg33cxb2h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kg33cxb2h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-left" {...props}></Icon>
