<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ye0u2pleo.css';
import '../../css/s/sj_e1kbmy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ye0u2pleo"/><path class="sj_e1kbmy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:framer-duo-stroke" {...props}></Icon>
