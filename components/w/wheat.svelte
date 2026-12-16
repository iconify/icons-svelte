<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yr34h6fnm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k yr34h6fnm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:wheat" {...props}></Icon>
