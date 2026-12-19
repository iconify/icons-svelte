<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mz11lmsco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mz11lmsco"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-2-plus" {...props}></Icon>
