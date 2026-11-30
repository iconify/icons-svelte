<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wy30_ptbi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wy30_ptbi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gradle-logo" {...props}></Icon>
