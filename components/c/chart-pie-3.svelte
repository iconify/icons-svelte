<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z53ibdcrb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z53ibdcrb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-pie-3" {...props}></Icon>
