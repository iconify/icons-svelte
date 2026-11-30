<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mt04kmbnx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mt04kmbnx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:greasy-fork-logo" {...props}></Icon>
