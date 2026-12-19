<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/am6ra7bef.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="am6ra7bef"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:2-ellipses-4" {...props}></Icon>
