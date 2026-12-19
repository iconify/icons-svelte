<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kwm0z4hzt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kwm0z4hzt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-user" {...props}></Icon>
