<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u3qm80bwh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u3qm80bwh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-line-left" {...props}></Icon>
