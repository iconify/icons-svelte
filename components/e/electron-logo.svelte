<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m0m5gstyl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m0m5gstyl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:electron-logo" {...props}></Icon>
