<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vq6fm8bvx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vq6fm8bvx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-triangle-up" {...props}></Icon>
