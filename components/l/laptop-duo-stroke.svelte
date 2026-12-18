<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zftm0hsfx.css';
import '../../css/h/hvzqtdkty.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zftm0hsfx"/><path class="hvzqtdkty"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:laptop-duo-stroke" {...props}></Icon>
