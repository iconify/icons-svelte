<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cyhcw6bbh.css';
import '../../css/y/y5wxwdbjv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cyhcw6bbh"/><path class="y5wxwdbjv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:building-apartment-two-duo-stroke" {...props}></Icon>
