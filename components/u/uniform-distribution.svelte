<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k9lwhcbmx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k9lwhcbmx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:uniform-distribution" {...props}></Icon>
