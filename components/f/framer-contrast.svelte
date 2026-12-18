<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sce-vo_8y.css';
import '../../css/e/edhvrsbcj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sce-vo_8y"/><path class="edhvrsbcj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:framer-contrast" {...props}></Icon>
