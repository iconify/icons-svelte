<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kkq9xx7co.css';
import '../../css/f/fqfgo3bve.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kkq9xx7co"/><path class="fqfgo3bve"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:thumb-reaction-like" {...props}></Icon>
