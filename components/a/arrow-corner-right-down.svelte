<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g4w2cbbem.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g4w2cbbem"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-corner-right-down" {...props}></Icon>
