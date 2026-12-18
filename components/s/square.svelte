<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cknam777h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cknam777h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:square" {...props}></Icon>
