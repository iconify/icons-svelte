<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e07lf09wq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e07lf09wq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:crosshair" {...props}></Icon>
