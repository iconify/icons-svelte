<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mno6fy0-l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mno6fy0-l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:google-pub-sub-logo" {...props}></Icon>
