<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mjndmu-_o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mjndmu-_o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-down-corner" {...props}></Icon>
