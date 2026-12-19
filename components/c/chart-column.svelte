<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z2n5h54qv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z2n5h54qv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-column" {...props}></Icon>
