<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t_c23zbfb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t_c23zbfb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-m" {...props}></Icon>
