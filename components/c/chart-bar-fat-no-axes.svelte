<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p1sb87iok.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p1sb87iok"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-bar-fat-no-axes" {...props}></Icon>
