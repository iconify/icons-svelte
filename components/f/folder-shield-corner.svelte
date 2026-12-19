<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w8tmuhbrz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w8tmuhbrz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-shield-corner" {...props}></Icon>
