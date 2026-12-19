<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/to-54gbbm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="to-54gbbm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-circle-diamond-triangle" {...props}></Icon>
