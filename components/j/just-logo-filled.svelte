<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sog8dsb0v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sog8dsb0v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:just-logo-filled" {...props}></Icon>
