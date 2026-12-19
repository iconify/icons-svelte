<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lgpbtfb6m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lgpbtfb6m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:divider-dashed" {...props}></Icon>
