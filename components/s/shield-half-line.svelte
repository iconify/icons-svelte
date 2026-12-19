<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/msq1o12wu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="msq1o12wu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-half-line" {...props}></Icon>
