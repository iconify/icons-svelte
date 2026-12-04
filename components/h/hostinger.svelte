<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vic-yr3wf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="vic-yr3wf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:hostinger" {...props}></Icon>
