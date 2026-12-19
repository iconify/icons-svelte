<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bn3yc0sbf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bn3yc0sbf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-column-fat" {...props}></Icon>
