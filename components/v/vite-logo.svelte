<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hrzmwy70b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hrzmwy70b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:vite-logo" {...props}></Icon>
