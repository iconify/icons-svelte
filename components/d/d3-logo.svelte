<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/flx4ohb_i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="flx4ohb_i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:d3-logo" {...props}></Icon>
