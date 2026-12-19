<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wjy_5i1lx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wjy_5i1lx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-letter-f" {...props}></Icon>
