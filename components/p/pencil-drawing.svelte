<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r9sa7pbeg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r9sa7pbeg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:pencil-drawing" {...props}></Icon>
