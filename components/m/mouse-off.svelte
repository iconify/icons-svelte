<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kzlk24bzn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kzlk24bzn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mouse-off" {...props}></Icon>
