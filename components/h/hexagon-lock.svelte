<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eg0sbp7np.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eg0sbp7np"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-lock" {...props}></Icon>
