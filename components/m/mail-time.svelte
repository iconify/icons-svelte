<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jfq4-megj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jfq4-megj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-time" {...props}></Icon>
