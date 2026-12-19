<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i06m1jb8j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i06m1jb8j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:medal-2" {...props}></Icon>
