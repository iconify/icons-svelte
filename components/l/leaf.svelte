<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ch2zvebvg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ch2zvebvg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:leaf" {...props}></Icon>
