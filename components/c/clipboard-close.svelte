<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vg29k98fi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vg29k98fi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:clipboard-close" {...props}></Icon>
