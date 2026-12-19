<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ubb5m2rmj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ubb5m2rmj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circles-around" {...props}></Icon>
