<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hxv3cabjh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hxv3cabjh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-k" {...props}></Icon>
