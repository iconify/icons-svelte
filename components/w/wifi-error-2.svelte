<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rkhh3rbem.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rkhh3rbem"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:wifi-error-2" {...props}></Icon>
