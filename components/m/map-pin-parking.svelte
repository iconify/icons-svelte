<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x1k3xpbng.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x1k3xpbng"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-pin-parking" {...props}></Icon>
