<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ie_pdxb-r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ie_pdxb-r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-dot" {...props}></Icon>
