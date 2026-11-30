<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h73a8zbfp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h73a8zbfp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cline-logo-filled" {...props}></Icon>
