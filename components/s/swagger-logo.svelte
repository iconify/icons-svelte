<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w51r39x6j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w51r39x6j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:swagger-logo" {...props}></Icon>
