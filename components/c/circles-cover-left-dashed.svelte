<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ivejlgxpv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ivejlgxpv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circles-cover-left-dashed" {...props}></Icon>
