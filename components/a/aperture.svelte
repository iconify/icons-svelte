<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/ts0d6tbbc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ts0d6tbbc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:aperture" {...props}></Icon>
