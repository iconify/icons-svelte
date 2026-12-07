<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ol8_plwuk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ol8_plwuk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:carets-from-axis-horizontal" {...props}></Icon>
