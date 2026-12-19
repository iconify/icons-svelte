<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/ql9a4abyx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ql9a4abyx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-pin-ai" {...props}></Icon>
