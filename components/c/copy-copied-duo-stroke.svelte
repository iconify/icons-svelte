<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jbyletblp.css';
import '../../css/b/bcrla3iho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jbyletblp"/><path class="bcrla3iho"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:copy-copied-duo-stroke" {...props}></Icon>
