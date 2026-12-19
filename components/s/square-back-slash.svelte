<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tiws_1boj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tiws_1boj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-back-slash" {...props}></Icon>
