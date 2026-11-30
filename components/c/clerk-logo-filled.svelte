<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m7nby7b0w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m7nby7b0w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:clerk-logo-filled" {...props}></Icon>
