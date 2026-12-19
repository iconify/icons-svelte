<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uxyfkebdp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uxyfkebdp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-2-close" {...props}></Icon>
