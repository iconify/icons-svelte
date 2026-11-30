<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q5j-q4hia.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q5j-q4hia"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nx-logo-filled" {...props}></Icon>
