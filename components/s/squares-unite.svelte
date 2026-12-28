<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rnnh8tooz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rnnh8tooz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:squares-unite" {...props}></Icon>
