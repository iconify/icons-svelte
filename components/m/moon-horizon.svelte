<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c76w36bps.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c76w36bps"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:moon-horizon" {...props}></Icon>
