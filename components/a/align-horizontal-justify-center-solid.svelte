<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k534iwtgp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k534iwtgp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:align-horizontal-justify-center-solid" {...props}></Icon>
