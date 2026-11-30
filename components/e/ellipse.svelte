<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vmmw2acvd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vmmw2acvd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ellipse" {...props}></Icon>
