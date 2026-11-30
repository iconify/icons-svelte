<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zievmpbpi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zievmpbpi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:crystal-logo-filled" {...props}></Icon>
