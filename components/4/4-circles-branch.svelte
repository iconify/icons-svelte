<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gcj31bodk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gcj31bodk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:4-circles-branch" {...props}></Icon>
