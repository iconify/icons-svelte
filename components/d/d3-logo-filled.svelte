<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mk8vndbev.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mk8vndbev"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:d3-logo-filled" {...props}></Icon>
