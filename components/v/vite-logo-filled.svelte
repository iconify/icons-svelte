<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a3axrkb1o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a3axrkb1o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:vite-logo-filled" {...props}></Icon>
