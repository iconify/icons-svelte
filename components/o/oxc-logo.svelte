<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nw7nv_8-r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nw7nv_8-r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:oxc-logo" {...props}></Icon>
