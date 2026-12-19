<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rmmojk5kt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rmmojk5kt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-key" {...props}></Icon>
