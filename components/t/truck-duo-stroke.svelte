<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/psikgb40q.css';
import '../../css/s/s0f29j-sd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="psikgb40q"/><path class="s0f29j-sd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:truck-duo-stroke" {...props}></Icon>
