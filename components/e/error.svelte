<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/llwz8-bva.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="llwz8-bva"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:error" {...props}></Icon>
