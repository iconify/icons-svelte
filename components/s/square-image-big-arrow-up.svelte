<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mos6fkbtb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mos6fkbtb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-image-big-arrow-up" {...props}></Icon>
