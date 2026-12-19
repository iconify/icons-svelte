<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ahzjxnx_m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ahzjxnx_m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-bar" {...props}></Icon>
