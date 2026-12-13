<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/th_mbh73b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="th_mbh73b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:java-solid" {...props}></Icon>
