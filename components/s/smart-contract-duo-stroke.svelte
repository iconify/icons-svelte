<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fd0mxhbci.css';
import '../../css/z/zm20zu2_b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fd0mxhbci"/><path class="zm20zu2_b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:smart-contract-duo-stroke" {...props}></Icon>
