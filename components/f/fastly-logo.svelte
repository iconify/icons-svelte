<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/ggabfk1wl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ggabfk1wl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fastly-logo" {...props}></Icon>
