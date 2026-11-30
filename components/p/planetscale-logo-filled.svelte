<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/plt32v25y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="plt32v25y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:planetscale-logo-filled" {...props}></Icon>
