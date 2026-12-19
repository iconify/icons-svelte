<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e9v6h2d9d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e9v6h2d9d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:corner-fat-left-up" {...props}></Icon>
