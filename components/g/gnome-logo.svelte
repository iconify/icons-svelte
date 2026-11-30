<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/coka8ilye.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="coka8ilye"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gnome-logo" {...props}></Icon>
