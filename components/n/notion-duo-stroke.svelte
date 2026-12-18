<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nvsn3nb4y.css';
import '../../css/h/hxt03ebmo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nvsn3nb4y"/><path class="hxt03ebmo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:notion-duo-stroke" {...props}></Icon>
