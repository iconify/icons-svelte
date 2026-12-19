<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vvk63t2tr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vvk63t2tr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-image" {...props}></Icon>
