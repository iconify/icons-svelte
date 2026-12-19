<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/ggxhbtbbz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ggxhbtbbz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-interaction-cursor" {...props}></Icon>
