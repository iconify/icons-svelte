<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zjtt9hb-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zjtt9hb-d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sparkles-2" {...props}></Icon>
