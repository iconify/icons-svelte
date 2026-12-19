<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n-sdq18ay.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n-sdq18ay"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:apply-variable" {...props}></Icon>
