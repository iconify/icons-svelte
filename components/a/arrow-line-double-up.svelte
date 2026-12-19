<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mjq4eabnu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mjq4eabnu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-line-double-up" {...props}></Icon>
