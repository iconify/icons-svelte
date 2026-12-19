<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sxgg1tblw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sxgg1tblw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:monitor-3-dots" {...props}></Icon>
