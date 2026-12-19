<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i3y2kcb8k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i3y2kcb8k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-pencil-corner" {...props}></Icon>
