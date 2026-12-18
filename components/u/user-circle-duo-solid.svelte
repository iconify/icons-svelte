<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/di1qgf_8z.css';
import '../../css/x/xnbaxhbbk.css';
import '../../css/x/xgndcwb3k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="di1qgf_8z"/><path class="xnbaxhbbk"/><path class="xgndcwb3k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:user-circle-duo-solid" {...props}></Icon>
