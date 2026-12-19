<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/skl0q93dh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="skl0q93dh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:refresh-2" {...props}></Icon>
