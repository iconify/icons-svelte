<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/azr4r-c1j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="azr4r-c1j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:vector-circle-solid" {...props}></Icon>
