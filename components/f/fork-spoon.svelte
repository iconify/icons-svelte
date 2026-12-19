<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kxhd8p3pu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kxhd8p3pu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:fork-spoon" {...props}></Icon>
