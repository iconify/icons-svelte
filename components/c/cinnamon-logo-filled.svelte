<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yspm9zbal.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yspm9zbal"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cinnamon-logo-filled" {...props}></Icon>
