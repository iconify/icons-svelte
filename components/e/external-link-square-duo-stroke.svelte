<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xh-1wdoen.css';
import '../../css/c/cqqurwxaa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xh-1wdoen"/><path class="cqqurwxaa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:external-link-square-duo-stroke" {...props}></Icon>
