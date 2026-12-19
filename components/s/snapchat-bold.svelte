<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ib1igmbhk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ib1igmbhk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:snapchat-bold" {...props}></Icon>
