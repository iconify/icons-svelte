<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qiiu0v6sb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="qiiu0v6sb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:jellyfin" {...props}></Icon>
