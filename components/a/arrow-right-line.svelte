<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vfaev8bto.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vfaev8bto"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-right-line" {...props}></Icon>
