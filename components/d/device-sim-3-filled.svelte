<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p5i6tzzva.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p5i6tzzva"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:device-sim-3-filled" {...props}></Icon>
