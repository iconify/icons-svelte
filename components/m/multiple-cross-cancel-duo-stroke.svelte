<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y7l2_p9wk.css';
import '../../css/o/o8oz51b4j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y7l2_p9wk"/><path class="o8oz51b4j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:multiple-cross-cancel-duo-stroke" {...props}></Icon>
