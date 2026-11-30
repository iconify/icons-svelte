<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tnjlfzb7h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tnjlfzb7h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:scrimba-logo" {...props}></Icon>
