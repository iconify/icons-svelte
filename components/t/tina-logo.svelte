<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w9_ql5vna.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w9_ql5vna"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:tina-logo" {...props}></Icon>
