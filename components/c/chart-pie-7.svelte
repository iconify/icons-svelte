<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lhh9dxbtr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lhh9dxbtr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-pie-7" {...props}></Icon>
