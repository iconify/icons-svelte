<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/skihx_bjo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="skihx_bjo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:map" {...props}></Icon>
