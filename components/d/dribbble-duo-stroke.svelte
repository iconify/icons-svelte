<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jlpnu3biu.css';
import '../../css/i/i1olzkbgu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jlpnu3biu"/><path class="i1olzkbgu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:dribbble-duo-stroke" {...props}></Icon>
