<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mb73urgnk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mb73urgnk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:point-lilith" {...props}></Icon>
