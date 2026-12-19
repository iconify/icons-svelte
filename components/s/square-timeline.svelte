<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ywjr4vhzo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ywjr4vhzo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-timeline" {...props}></Icon>
