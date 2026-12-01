<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jxdz75ibl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jxdz75ibl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:chart-donut-2-filled" {...props}></Icon>
