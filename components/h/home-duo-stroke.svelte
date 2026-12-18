<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zrk78qizg.css';
import '../../css/e/e3kqj2kge.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zrk78qizg"/><path class="e3kqj2kge"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:home-duo-stroke" {...props}></Icon>
