<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/la84wemhz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="la84wemhz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rocky-linux-logo" {...props}></Icon>
