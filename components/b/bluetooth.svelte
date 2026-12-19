<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ly-5lubjd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ly-5lubjd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bluetooth" {...props}></Icon>
