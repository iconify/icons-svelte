<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zc2auqb8k.css';
import '../../css/u/u-sh2v68h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zc2auqb8k"/><path class="u-sh2v68h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cloud-sun-duo-stroke" {...props}></Icon>
