<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yq5ru6buo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yq5ru6buo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:smartphone-vibrate" {...props}></Icon>
