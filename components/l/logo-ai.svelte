<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xhkxtpb0t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xhkxtpb0t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:logo-ai" {...props}></Icon>
